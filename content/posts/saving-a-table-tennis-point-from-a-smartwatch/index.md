---
title: "How Uchiva Keeps Score When Two Watches Disagree"
description: "How Uchiva scores from paired watches, handles lost replies and competing taps, and ships changes with OpenSpec and Argo CD."
draft: true
tags: ["Uchiva", "Distributed Systems", "Engineering"]
---

My wife and I used to pull out a phone after each game of table tennis and open an app to record who won. Even that small pause broke the rhythm. Keeping score on the phone would have meant reaching for it after every rally.

I built [Uchiva][repo], an open-source scorekeeper, so we could tap a watch and get back to playing. Say you’re up 10–9, win the next rally, and tap to score. PostgreSQL saves the winning point, but the reply never makes it back. The watch has to retry a write that might already have succeeded.

## How a tap reaches PostgreSQL

The watch sends the tap to its paired phone. Apple Watch uses Watch Connectivity, and Wear OS uses the Wear OS Data Layer. The signed-in phone then calls the NestJS API over HTTP.

The API is a modular monolith. Scoring, players, and sessions live in separate NestJS modules and run in the same process. PostgreSQL stores the authoritative score and game history. [NestJS app module][app-module]

{{< figure class="detail-schematic" src="uchiva-runtime-schematic.svg" width="420" height="252" caption="Figure 1. The phone forwards writes to NestJS. Viewers fetch the saved score over HTTP." alt="Apple Watch sends points via iPhone and Wear OS via Android. Their phones use the NestJS API, which saves the score and history to PostgreSQL. PostgreSQL notifies the API after a commit. The web dashboard receives SSE hints and reads saved snapshots over HTTP." >}}

The live scoreboard uses publish/subscribe. PostgreSQL delivers revision notifications on commit via `LISTEN/NOTIFY`, and NestJS relays them to subscribed phones and browsers over server-sent events (SSE). The notification tells clients to fetch a fresh snapshot over HTTP. A client that misses a notification while disconnected can read the latest saved score when it reconnects. [Live updates architecture][architecture] · [Listener reconnect test][listener-test]

### Where it runs on Google Cloud

Terraform provisions our shared Google Cloud platform in Warsaw. The infrastructure as code lives in an open-source repo alongside the Kubernetes manifests. On the K3s cluster, Traefik routes HTTPS to the container that serves the API and React dashboard. NestJS connects directly to Cloud SQL for PostgreSQL. Schema migrations use a separate database role. [Infrastructure repo][infra-readme] · [Migration design][migration-design]

{{< figure class="detail-schematic" src="/images/plates/infra-schematic.svg" width="420" height="221" caption="Figure 2. Terraform provisions Google Cloud resources. Argo CD reconciles workloads on K3s." alt="Terraform provisions the shared Google Cloud platform in Warsaw. Argo CD reconciles workloads on the K3s cluster. K3s pulls Uchiva's image from Artifact Registry, and the app connects to Cloud SQL for PostgreSQL." >}}

## Optimistic UI and idempotent writes

In a game to 11, you have to win by two. When the leader taps at 10–9, the watch saves the action to a local outbox and vibrates. Its optimistic UI shows a provisional 11–9 right away. The win celebration waits for the server to confirm the point. [Game rules][rules] · [Watch scoreboard spec][watch-spec]

The outbox keeps pending points for the same player and game across disconnects and restarts. If the reply goes missing, the watch can resend the queued action with its original `actionId` and payload. Here’s what the phone sends to `POST /api/competitions/:id/games/:gameId/points`.

```json
{
  "playerId": "053ec63f-7869-4ad0-9dbb-f0e452198b2e",
  "actionId": "e8f74dc8-65f7-486b-8ced-f060cb773caa",
  "expectedSequence": 20,
  "modeVersion": 1
}
```

The API uses `actionId` as an idempotency key scoped to the game. When the same caller resends the same command after a lost reply, the API returns the current saved score and leaves the history alone. In this example, the score stays 11–9. [Point retry handling][point-service]

{{< figure class="detail-schematic" src="uchiva-scoring-schematic.svg" width="420" height="202" caption="Figure 3. A retry reuses the action ID, so a lost reply cannot double-count the point." alt="At 10–9 the watch queues point A and shows a provisional 11–9. The paired phone forwards point A to NestJS, which commits the score. The reply is lost. Retrying point A with the same action ID returns the saved 11–9 with one point counted." >}}

### When both watches claim the same rally

In two-watch mode, both players can claim the same rally. They send different action IDs, so these are two distinct writes. Uchiva uses optimistic concurrency control here. Each watch sends the history version it last saw as `expectedSequence`. A PostgreSQL advisory lock serializes the version check and write within each competition. The first valid claim advances the sequence, and the second gets a conflict because it used the old version. A separate `modeVersion` check catches taps queued before a switch between single-scorer and two-watch modes. [Scoring transaction][point-tx] · [Competing claims test][claim-test]

The game history is an append-only event log. Undoing the winning point adds an event that reopens the game at 10–9. Redo adds another event that restores the win. The history sequence increases in both cases, so a client can accept 10–9 as newer than 11–9. [Correction rules][history]

### Why I moved the backend off Cloudflare

My wife and I tested the whole path from the start with my Apple Watch and her Samsung Galaxy Watch. An early version also let us score by voice on Wear OS. The watch sent clips through the phone to Whisper on Cloudflare Workers AI. The noise where we played made the recordings unusable for scoring, so I removed voice input. [Voice scoring design][voice-design] · [Removal PR][voice-removal]

Tap scoring still had a latency problem. On Cloudflare, a tap sometimes took up to ten seconds to register while the phone waited for the backend response. Writes went through a public Worker and a NestJS container, then through a private HTTP gateway to Cloudflare D1 (SQLite). A Durable Object relayed live updates. [Cloudflare-era architecture][old-architecture]

The move to Google Cloud took the Worker and HTTP gateway out of the write path. PostgreSQL commit notifications took over from the Durable Object relay. Scoring felt immediate when we played after the move.

## How I ship a scoring change

I use OpenSpec for spec-driven development. Before implementation, I can review what a change is supposed to do in the same Markdown files that Codex or Google Antigravity will work from. The proposal and requirements live in Git alongside the design and task checklist. [OpenSpec getting started][openspec-start] · [Supported tools][openspec-tools]

App changes live in Uchiva. The Wear OS hold-to-undo gesture, for example, went through a proposal PR and a separate implementation PR. For changes that span repositories, I register a local checkout of `vhonta-dev/specs` as a shared OpenSpec store. It holds the requirements for the Google Cloud platform, Kubernetes, and GitOps. [Hold-to-undo proposal][wear-undo-proposal] · [Implementation PR][wear-undo-implementation] · [Shared store setup][shared-spec-workflow]

{{< figure class="detail-schematic" src="uchiva-openspec-schematic.svg" width="420" height="230" caption="Figure 4. App requirements live with Uchiva. Cross-repo requirements live in the shared spec store." alt="Uchiva keeps app specs in its repository and platform specs in a shared store. An OpenSpec change folder records the proposal, spec changes, design, and tasks. A coding agent implements the change. Review and tests verify it before accepted specs are synced and the change is archived." >}}

### Getting the scoreboard in one round trip

Even after the migration, the phone made two API calls for each point. It saved the point, then fetched the updated scoreboard. I proposed adding `?view=scoreboard` so the write could return the saved scoreboard in the same response. The default response stayed compatible with older clients. [Optimization proposal][watch-optimization]

The API tests checked that the new response matched a separate scoreboard read and that stale undo requests still returned a conflict. The iPhone and Android bridges adopted the option in separate PRs. When the change was archived, the checklist still had an open cross-client check for reconnects, conflicts, and HTTP request counts. [API change][pr170] · [iPhone and Apple Watch][apple-optimization] · [Android and Wear OS][android-optimization] · [Archived checklist][optimization-checklist]

### From a tested image to K3s

For backend and web releases, GitHub Actions runs the checks on `main`, smoke-tests the container, and publishes it to Artifact Registry. The workflow opens a PR in `infra` with the image digest and source commit. Argo CD watches that repo for GitOps deployments. Once the PR merges, it reconciles K3s with the manifests in Git. If the release needs a schema change, a separate job applies it. [Release workflow][publish-workflow] · [Example promotion PR][image-promotion] · [Argo CD configuration][argocd-source] · [Migration runbook][onboarding-runbook]

{{< figure class="detail-schematic" src="uchiva-deployment-schematic.svg" width="420" height="188" caption="Figure 5. The infrastructure PR pins the tested image by digest. Argo CD deploys it after merge." alt="GitHub Actions builds and tests the image from Uchiva main and publishes it to Artifact Registry. The workflow opens an infrastructure pull request pinned to the digest. After merge, Argo CD reconciles the K3s deployment, which pulls that image." >}}

For the scoring optimization, I pinned the tested digest in `infra`. That image also ran a daily housekeeping CronJob, which had its own proposal in the shared spec store. [Image promotion][optimization-release] · [Platform proposal][platform-optimization] · [CronJob PR][housekeeping-job]

---

Get Uchiva for [iPhone and Apple Watch on the App Store][app-store]. The Android and Wear OS apps are in closed testing on Google Play.

{{< button href="mailto:vitalii.honta@gmail.com?subject=Uchiva%20Android%20closed%20testing" label="Email me to join Android testing" >}}

[repo]: https://github.com/vhonta-dev/uchiva
[app-store]: https://apps.apple.com/gb/app/uchiva/id6848638737
[app-module]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/app.module.ts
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
[voice-design]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-07-add-hands-free-wear-scoring/design.md
[voice-removal]: https://github.com/vhonta-dev/uchiva/pull/125
[migration-design]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-23-migrate-to-gcp/design.md
