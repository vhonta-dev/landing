---
title: "What It Takes to Save One Table Tennis Point From a Smartwatch"
description: "Inside Uchiva's watch-to-PostgreSQL scoring path: optimistic UI, idempotent retries, optimistic concurrency, moving from Cloudflare to K3s on Google Cloud, and cross-repo specs with OpenSpec."
draft: true
tags: ["Uchiva", "Distributed Systems", "Engineering"]
---

Before I built [Uchiva][repo]—an open-source table tennis scorekeeper for watches, phones, and browsers—I only tracked who won each game. Reaching for a phone after every rally breaks the rhythm of play. Moving scorekeeping onto smartwatches sounded straightforward until my wife and I tested paired watches—my Apple Watch and her Samsung Galaxy Watch—against the first deployed backend on Cloudflare. Even with simple touch scoring, some taps took up to ten seconds to register.

That delay forced a redesign across the entire stack. A single tap on a wrist now spans two mobile bridges, an optimistic local queue, an idempotent PostgreSQL write path, a server-sent event stream, a different cloud topology, and a cross-repository specification workflow. You can try Uchiva on the [web][uchiva-web] or [download it on the App Store][app-store] (currently available across Europe, the Middle East, and Central Asia); the Android and Wear OS app is currently in Google Play closed testing.

## From a wrist tap to a committed row

Neither watch talks directly to the backend: Apple Watch routes commands through its paired iPhone over Watch Connectivity, and Wear OS routes through Android over the Wear OS Data Layer. The signed-in phone sends the HTTP write to a shared NestJS API, which commits the score and ordered game history to PostgreSQL and notifies observers over SSE.

{{< figure class="detail-schematic" src="uchiva-runtime-schematic.svg" width="420" height="252" caption="Figure 1. End-to-end write and live-update path from paired watches through phones, NestJS, and PostgreSQL." alt="Apple Watch sends points via iPhone and Wear OS via Android. Their phones use the NestJS API, which saves the score and history to PostgreSQL. PostgreSQL notifies the API after a commit. The web dashboard receives SSE hints and reads saved snapshots over HTTP." >}}

When a player taps at `10–9` in a game to 11, three requirements collide:

1. **Immediate feedback on the wrist.** Players need to glance at the score and serve the next ball without waiting on a cellular round trip.
2. **Exactness across retries and two watches.** Bluetooth drops, phone replies get lost, and two players can claim the same rally at once.
3. **Reversible match points.** An accidental tap at `10–9` finishes the game at `11–9`; undoing it must reopen play without breaking observers.

## Making optimistic taps safe to retry

At `10–9`, one more point for the leader wins the game (games go to 11, win by two). As soon as the watch queues the tap, it projects a provisional `11–9` and vibrates to acknowledge the gesture—while holding back the win celebration until the server confirms the commit.

Optimistic UI turns a lost reply into a correctness problem. If NestJS commits `11–9` in PostgreSQL and the reply drops on the way back through the phone, the watch still holds a pending point. Retrying with a fresh command would count the rally twice.

{{< figure class="detail-schematic" src="uchiva-scoring-schematic.svg" width="420" height="202" caption="Figure 2. Idempotent retry with a stable actionId prevents a lost reply from double-counting the winning point." alt="At 10–9 the watch queues point A and shows a provisional 11–9. The paired phone forwards point A to NestJS, which commits the score. The reply is lost. Retrying point A with the same action ID returns the saved 11–9 with one point counted." >}}

To keep retries idempotent, the watch assigns a stable `actionId` when it first queues the tap and resends the same payload until confirmed. Every point write to `POST /api/competitions/:id/games/:gameId/points` carries four fields:

```json
{
  "playerId": "053ec63f-7869-4ad0-9dbb-f0e452198b2e",
  "actionId": "e8f74dc8-65f7-486b-8ced-f060cb773caa",
  "expectedSequence": 20,
  "modeVersion": 1
}
```

The database keys commands by game and `actionId`. A retry from the same actor returns the already-saved `11–9` state without adding a second point ([point retry handling][point-service], [game rules][rules], [watch scoreboard spec][watch-spec]).

## Resolving competing watches, undo, and missed updates

Idempotency handles one watch retrying the same intent. Two-watch mode introduces a harder case: both players see `10–9` and tap their own watches for the same rally. Each request arrives with a distinct, valid `actionId`, yet both carry `expectedSequence: 20`.

Inside the [scoring transaction][point-tx], PostgreSQL takes a competition-scoped lock to serialize writes for that competition:

- **Competing claims:** The first valid write checks `expectedSequence` and `modeVersion` (`modeVersion` blocks an uncommitted tap from applying after switching between single-scorer and two-watch mode), appends the point (and finish event if the game ended), and advances the sequence. The second write sees a stale sequence and receives a conflict rather than blindly incrementing the score ([competing claims test][claim-test]).
- **Reversible match points:** Undo is not "subtract one." It sends its own retryable `actionId`, the exact target point ID, and the expected history version. Undoing the winning point reopens the game at `10–9` while the history sequence *still advances*—so clients must judge freshness by history version, never by a higher score ([correction rules][history]).
- **Recoverable live views:** When a transaction commits, PostgreSQL emits a revision notification and NestJS pushes an SSE wake-up hint. Phones and browsers then fetch an authorized snapshot. Because hints carry no authoritative state, any viewer that misses events catches up cleanly from a fresh snapshot on reconnect ([live updates architecture][architecture], [listener reconnect test][listener-test]).

## Cutting the round trip: from Cloudflare to Google Cloud

Even with an optimistic watch UI, the confirmation loop still felt sluggish on the original Cloudflare deployment. Every write had to cross a public Worker, a NestJS container, and a private HTTP gateway into Cloudflare D1 (SQLite), while a separate Durable Object relayed update hints back out.

I migrated the backend to a shared Google Cloud platform in Warsaw provisioned with Terraform in [`vhonta-dev/infra`][infra-readme]. On GCP, Traefik routes HTTPS to a single container on K3s running both the NestJS API and the React dashboard. NestJS connects directly to Cloud SQL for PostgreSQL—with separate runtime and schema-migration roles—and serves the SSE stream itself from commit notifications ([Cloudflare-era architecture][old-architecture], [migration design][migration-design]).

After the move, scoring felt immediate in live play. That is a firsthand observation of the full watch-to-database round trip across both deployments rather than a synthetic microbenchmark, and removing the Worker, HTTP gateway, and Durable Object relay eliminated the hops we felt at the table.

{{< figure class="detail-schematic" src="/images/plates/infra-schematic.svg" width="420" height="221" caption="Figure 3. Shared GCP platform in Warsaw: Terraform provisions infrastructure, Argo CD reconciles K3s, and NestJS talks directly to Cloud SQL." alt="Terraform provisions the shared Google Cloud platform in Warsaw. Argo CD reconciles workloads on the K3s cluster. K3s pulls Uchiva's image from Artifact Registry, and the app connects to Cloud SQL for PostgreSQL." >}}

### Digest-pinned GitOps delivery

Keeping application code and platform manifests in separate repositories also gave me an auditable release path from commit to cluster:

{{< figure class="detail-schematic" src="uchiva-deployment-schematic.svg" width="420" height="188" caption="Figure 4. GitHub Actions publishes immutable digests and opens an infrastructure PR for Argo CD to reconcile." alt="GitHub Actions builds and tests the image from Uchiva main and publishes it to Artifact Registry. The workflow opens an infrastructure pull request pinned to the digest. After merge, Argo CD reconciles the K3s deployment, which pulls that image." >}}

1. **Build.** When a backend or web change lands on `main`, [GitHub Actions][publish-workflow] runs tests, builds and smoke-tests the container image, and publishes it to Artifact Registry.
2. **Promote.** The workflow opens an [infrastructure PR][image-promotion] pinning the exact image digest and source commit for the app and its background jobs.
3. **Deploy.** Merging that PR triggers [Argo CD][argocd-source] to reconcile the manifests on K3s. Schema changes run separately as a migration job under the dedicated migration role ([migration runbook][onboarding-runbook]).

## Coordinating cross-repo changes with OpenSpec

Changing how a single point is saved touches a NestJS API, two phone bridges, two watch apps, and a separate `infra` repository. Keeping specifications, code, and coding agents aligned across all of them becomes its own bottleneck.

I use [OpenSpec][openspec-start] to keep requirements next to the code in Git. Product specs live in Uchiva's `openspec/specs/` directory (for example, the [Wear OS hold-to-undo proposal][wear-undo-proposal] and [implementation][wear-undo-implementation]). Changes that span application and platform boundaries use a local checkout of `vhonta-dev/specs` registered as a [shared OpenSpec store][shared-spec-workflow]. Because every change lives as plain Markdown—proposal, spec deltas, design, and task checklist—I switch between Codex and Google Antigravity on the same files without losing context ([supported tools][openspec-tools]).

{{< figure class="detail-schematic" src="uchiva-openspec-schematic.svg" width="420" height="230" caption="Figure 5. Spec-driven change lifecycle across the Uchiva repo and the shared platform store." alt="Uchiva keeps app specs in its repository and platform specs in a shared store. An OpenSpec change folder records the proposal, spec changes, design, and tasks. The coding agent implements the change. Review and tests verify it before accepted specs are synced and the change is archived." >}}

### Case study: cutting the second HTTP call on every tap

After the GCP migration, one unnecessary hop still remained in the protocol: after a point write succeeded, the phone made a second HTTP request just to fetch the updated watch scoreboard. I opened an [optimization proposal][watch-optimization] to collapse those two calls into one:

1. **Specify.** Add an opt-in `?view=scoreboard` query parameter on the point mutation so updated phones receive the saved scoreboard directly in the write response, while older clients keep the default payload.
2. **Implement and test.** The [API PR][pr170] added the compact response, verified parity against a standard scoreboard read, and confirmed stale undos still conflict. Separate PRs updated the [iPhone/Apple Watch][apple-optimization] and [Android/Wear OS][android-optimization] bridges.
3. **Release.** I pinned the tested image digest in [`infra`][optimization-release] alongside a daily housekeeping CronJob that landed under the [shared platform proposal][platform-optimization] ([CronJob PR][housekeeping-job]). When I archived the change, its [checklist][optimization-checklist] honestly preserved the cross-device manual checks still awaiting live testing.

## What a single tap actually takes

At `10–9`, a player only wants a tap that registers immediately and a score nobody has to argue about. Getting there meant separating local gesture feedback from durable confirmation, making every write idempotent and version-checked in PostgreSQL, stripping redundant hops out of both the HTTP protocol and the cloud topology, and treating cross-repo changes as explicit, versioned specs.

If you want to try Uchiva on Android and Wear OS, I am currently looking for closed-testing testers on Google Play. Send me an email and I will add you to the tester list.

{{< button href="mailto:vitalii.honta@gmail.com?subject=Uchiva%20Android%20closed%20testing" label="Email me to join Android testing" >}}

[repo]: https://github.com/vhonta-dev/uchiva
[uchiva-web]: https://uchiva.vhonta.dev/about
[app-store]: https://apps.apple.com/gb/app/uchiva/id6848638737
[architecture]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/ARCHITECTURE.md#L55-L73
[rules]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/game-rules.ts#L9-L41
[watch-spec]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/specs/watch-game-scoreboard/spec.md
[point-service]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/competitions.service.ts#L964-L1073
[claim-test]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/deploy/database.test.js#L1200-L1257
[point-tx]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/persistence/competitions.dao.ts#L1181-L1249
[history]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/specs/game-history/spec.md#L9-L70
[listener-test]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/deploy/competition-events-postgres.test.js
[infra-readme]: https://github.com/vhonta-dev/infra/blob/b089aba09cf73cedd26a6a68aff76b639e432a8b/README.md#L3-L14
[publish-workflow]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/.github/workflows/publish-image.yml#L37-L65
[image-promotion]: https://github.com/vhonta-dev/infra/pull/56
[argocd-source]: https://github.com/vhonta-dev/infra/blob/b089aba09cf73cedd26a6a68aff76b639e432a8b/scripts/gitops/render-application.py#L79-L98
[onboarding-runbook]: https://github.com/vhonta-dev/infra/blob/b089aba09cf73cedd26a6a68aff76b639e432a8b/docs/uchiva-onboarding-runbook.md
[openspec-start]: https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md
[openspec-tools]: https://github.com/Fission-AI/OpenSpec/blob/main/docs/supported-tools.md
[wear-undo-proposal]: https://github.com/vhonta-dev/uchiva/pull/109
[wear-undo-implementation]: https://github.com/vhonta-dev/uchiva/pull/111
[shared-spec-workflow]: https://github.com/vhonta-dev/specs/blob/604933ec9a330d5376c29c2037bff3b49be7b5a1/README.md#L23-L40
[watch-optimization]: https://github.com/vhonta-dev/uchiva/pull/167
[pr170]: https://github.com/vhonta-dev/uchiva/pull/170
[apple-optimization]: https://github.com/vhonta-dev/uchiva/pull/172
[android-optimization]: https://github.com/vhonta-dev/uchiva/pull/173
[platform-optimization]: https://github.com/vhonta-dev/specs/pull/13
[housekeeping-job]: https://github.com/vhonta-dev/infra/pull/40
[optimization-release]: https://github.com/vhonta-dev/infra/pull/42
[optimization-checklist]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-29-optimize-watch-and-mobile-scoring/tasks.md
[old-architecture]: https://github.com/vhonta-dev/uchiva/blob/6980d9ae17e4589bf79fcdaea31a83fb092c9097/ARCHITECTURE.md
[migration-design]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-23-migrate-to-gcp/design.md
