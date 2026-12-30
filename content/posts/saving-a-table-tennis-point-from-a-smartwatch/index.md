---
title: "Saving a Table Tennis Point From a Smartwatch"
description: "How Uchiva saves points from two watches, handles retries and undo, and deploys to K3s on Google Cloud."
draft: true
tags: ["Uchiva", "Distributed Systems", "Engineering"]
---

After each game of table tennis, we’d take out a phone and open an app just to record who won. Even that short pause broke the rhythm a little. Keeping score on the phone would have meant doing it after every rally.

I built [Uchiva][repo], an open-source scorekeeper that lets players record points from a watch and follow the same game on a phone or in a browser. My wife and I tested the first version with my Apple Watch and her Samsung Galaxy Watch. With the backend on Cloudflare, a tap could take up to ten seconds to register.

Now suppose the database saves the point and the watch never gets the reply. How does it retry the tap without awarding another point?

## From a wrist tap to a committed row

An Apple Watch sends the tap to its paired iPhone over Watch Connectivity. A Wear OS watch uses the Wear OS Data Layer to reach its Android phone. The signed-in phone then makes an HTTP request to the NestJS API. The API saves the score and ordered game history in PostgreSQL, then sends update hints to viewers over server-sent events (SSE).

{{< figure class="detail-schematic" src="uchiva-runtime-schematic.svg" width="420" height="252" caption="Figure 1. End-to-end write and live-update path from paired watches through phones, NestJS, and PostgreSQL." alt="Apple Watch sends points via iPhone and Wear OS via Android. Their phones use the NestJS API, which saves the score and history to PostgreSQL. PostgreSQL notifies the API after a commit. The web dashboard receives SSE hints and reads saved snapshots over HTTP." >}}

## Showing the point before the server replies

In table tennis, a game goes to 11 and you have to win by two. At `10–9`, one more point wins it for the leader. When the leader taps, the watch queues the point, vibrates, and shows a provisional `11–9`. It waits for the server to confirm the write before celebrating the win.

Suppose PostgreSQL commits `11–9` but the reply gets lost on the way back through the phone. The watch still has a pending point. It needs to retry in a way that lets the API recognize the original tap.

{{< figure class="detail-schematic" src="uchiva-scoring-schematic.svg" width="420" height="202" caption="Figure 2. Idempotent retry with a stable actionId prevents a lost reply from double-counting the winning point." alt="At 10–9 the watch queues point A and shows a provisional 11–9. The paired phone forwards point A to NestJS, which commits the score. The reply is lost. Retrying point A with the same action ID returns the saved 11–9 with one point counted." >}}

The watch assigns an `actionId` when it queues the tap and resends the same payload until it gets confirmation. A request to `POST /api/competitions/:id/games/:gameId/points` looks like this:

```json
{
  "playerId": "053ec63f-7869-4ad0-9dbb-f0e452198b2e",
  "actionId": "e8f74dc8-65f7-486b-8ced-f060cb773caa",
  "expectedSequence": 20,
  "modeVersion": 1
}
```

The database keys commands by game and `actionId`. If the same caller retries the action, the API returns the saved `11–9` state. The rally counts once. [Point retry handling][point-service] · [Game rules][rules] · [Watch scoreboard spec][watch-spec]

## When two watches claim the same point

Now suppose both players see `10–9` and claim the same rally. They each send a different `actionId`, with the same `expectedSequence: 20`.

The scoring transaction takes a lock for the competition. The first valid request checks `expectedSequence` and `modeVersion`, appends the point and any game-finish event, then advances the sequence. By the time the second request runs, sequence `20` is stale, so the API returns a conflict. The `modeVersion` check also catches a tap queued before someone switched between single-scorer and two-watch mode. [Scoring transaction][point-tx] · [Competing claims test][claim-test]

Undo targets a specific point ID and carries its own `actionId` and expected history version. Undoing the winning point takes the score back to `10–9` and reopens the game. The history sequence still moves forward, so clients use that number to tell which score is newer. [Correction rules][history]

After a commit, PostgreSQL sends a revision notification and NestJS relays an SSE hint. That hint tells phones and browsers to fetch an authorized snapshot. A viewer that misses updates can fetch the latest snapshot when it reconnects. [Live updates architecture][architecture] · [Listener reconnect test][listener-test]

## Cutting the round trip: from Cloudflare to Google Cloud

The watch could show a provisional score immediately, but confirmation still took too long on Cloudflare. A write passed through a public Worker, a NestJS container, and a private HTTP gateway to Cloudflare D1 (SQLite). A separate Durable Object relayed update hints. [Cloudflare-era architecture][old-architecture]

I moved the backend to our shared Google Cloud setup in Warsaw. Terraform provisions it from `vhonta-dev/infra`. Traefik routes HTTPS to a container on K3s that runs both the NestJS API and the React dashboard. The API connects directly to Cloud SQL for PostgreSQL and serves the SSE stream from commit notifications. The app and the schema migration job connect with separate database roles. [Infrastructure repository][infra-readme] · [Migration design][migration-design]

After the move, scoring felt immediate when we played. The Worker, HTTP gateway, and Durable Object relay were all out of the request and update paths.

{{< figure class="detail-schematic" src="/images/plates/infra-schematic.svg" width="420" height="221" caption="Figure 3. Shared GCP platform in Warsaw: Terraform provisions infrastructure, Argo CD reconciles K3s, and NestJS talks directly to Cloud SQL." alt="Terraform provisions the shared Google Cloud platform in Warsaw. Argo CD reconciles workloads on the K3s cluster. K3s pulls Uchiva's image from Artifact Registry, and the app connects to Cloud SQL for PostgreSQL." >}}

### From a commit to the cluster

The deployment manifests live in `infra`, so the release workflow sends that repository the exact image digest to deploy.

{{< figure class="detail-schematic" src="uchiva-deployment-schematic.svg" width="420" height="188" caption="Figure 4. GitHub Actions publishes immutable digests and opens an infrastructure PR for Argo CD to reconcile." alt="GitHub Actions builds and tests the image from Uchiva main and publishes it to Artifact Registry. The workflow opens an infrastructure pull request pinned to the digest. After merge, Argo CD reconciles the K3s deployment, which pulls that image." >}}

1. When a backend or web change lands on `main`, GitHub Actions runs tests, builds and smoke-tests the image, and publishes it to Artifact Registry. [Release workflow][publish-workflow]
2. The workflow opens a PR in `infra` that records the image digest and source commit for the app and its background jobs. [Example promotion PR][image-promotion]
3. After the PR merges, Argo CD reconciles the K3s manifests. A separate job applies schema changes. [Argo CD configuration][argocd-source] · [Migration runbook][onboarding-runbook]

## Coordinating cross-repo changes with OpenSpec

I use OpenSpec to keep requirements in Git. Uchiva’s app specs live in `openspec/specs/`. The Wear OS hold-to-undo change is one example of a proposal and its follow-up implementation. For changes that span the app and infrastructure, I use a local checkout of `vhonta-dev/specs` as the shared OpenSpec store. [OpenSpec getting started][openspec-start] · [Hold-to-undo proposal][wear-undo-proposal] · [Implementation PR][wear-undo-implementation] · [Shared store setup][shared-spec-workflow]

An OpenSpec change records the proposal, changes to requirements, design, and task checklist in Markdown. I’ve used both Codex and Google Antigravity with those same files. [Supported tools][openspec-tools]

{{< figure class="detail-schematic" src="uchiva-openspec-schematic.svg" width="420" height="230" caption="Figure 5. Spec-driven change lifecycle across the Uchiva repo and the shared platform store." alt="Uchiva keeps app specs in its repository and platform specs in a shared store. An OpenSpec change folder records the proposal, spec changes, design, and tasks. The coding agent implements the change. Review and tests verify it before accepted specs are synced and the change is archived." >}}

### Removing the second HTTP call

After the migration, the phone still made two requests for every point. It saved the point, then fetched the updated watch scoreboard. I proposed adding `?view=scoreboard` so updated phones could get the saved scoreboard in the write response. Older clients could keep using the default response. [Optimization proposal][watch-optimization]

The API tests checked that the new response matched a separate scoreboard read and that stale undo requests still returned a conflict. The iPhone and Android bridges picked up the change in separate PRs. [API change][pr170] · [iPhone and Apple Watch][apple-optimization] · [Android and Wear OS][android-optimization]

I pinned the tested image digest in `infra`. The same release also picked up a daily housekeeping CronJob from a shared platform proposal. When I archived the scoring change, its checklist still had manual checks for real devices open. [Image promotion][optimization-release] · [Platform proposal][platform-optimization] · [CronJob PR][housekeeping-job] · [Scoring checklist][optimization-checklist]

---

You can try Uchiva [on the web][uchiva-web]. It’s also [on the App Store][app-store] across Europe, the Middle East, and Central Asia. The Android and Wear OS apps are in closed testing on Google Play. Email me if you’d like to join.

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
