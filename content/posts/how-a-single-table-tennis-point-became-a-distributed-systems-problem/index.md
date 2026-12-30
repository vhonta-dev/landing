---
title: "How a Single Table Tennis Point Became a Distributed Systems Problem"
description: "How Uchiva saves a point from a paired watch and deploys to Google Cloud with Terraform, K3s, and Argo CD."
draft: true
tags: ["Uchiva", "Distributed Systems", "Engineering"]
---

Uchiva is a free, open-source table tennis scorekeeper for watches, phones, and browsers. Apple Watch sends points through its paired iPhone using Watch Connectivity. Wear OS uses the Wear OS Data Layer to reach its paired Android phone. The signed-in phone sends the point to a shared NestJS API, which saves the score and game history in PostgreSQL. [Uchiva repository][repo] · [Scoring architecture][architecture]

## What happens when you tap

At 10–9, one more point for the player ahead wins a game to 11. The watch can show 11–9 and vibrate as soon as it queues the tap. The win celebration waits for the server to confirm the result. If the reply goes missing after the save, the watch can retry the same action ID and get back the saved score. [Game rules][rules] · [Watch scoreboard requirements][watch-spec] · [Point retry handling][point-service]

{{< figure class="detail-schematic" src="uchiva-scoring-schematic.svg" width="420" height="202" alt="At 10–9 the watch queues point A and shows a provisional 11–9. The paired phone forwards point A to NestJS, which commits the score. The reply is lost. Retrying point A with the same action ID returns the saved 11–9 with one point counted." >}}

Two watches can also submit *different* claims from the same score. Each claim carries the game history version the player saw. PostgreSQL serializes scoring writes per competition, so the first valid claim advances history and the second gets a conflict. Undo uses an exact point ID and the expected history version. Undoing the winner reopens the game at 10–9 even as the history version advances. [Competing claims test][claim-test] · [Scoring transaction][point-tx] · [Correction rules][history]

Phones and browsers receive a server-sent event when their view may have changed, then fetch an authorized snapshot. PostgreSQL sends the revision notification when the transaction commits. A viewer that misses a notification can catch up from a fresh snapshot after reconnecting. [Live updates architecture][architecture] · [Listener reconnect test][listener-test]

## How Uchiva runs on Google Cloud

Terraform in `vhonta-dev/infra` provisions the shared Google Cloud platform in Warsaw. K3s, a lightweight Kubernetes distribution, runs the workloads. Traefik routes HTTPS to a single container that serves both the NestJS API and the React dashboard. The API connects directly to Cloud SQL for PostgreSQL, with separate runtime and schema-migration roles. [Infrastructure repository][infra-readme] · [Application runtime][runtime] · [Database architecture][database]

{{< figure class="detail-schematic" src="/images/plates/infra-schematic.svg" width="420" height="132" alt="Terraform provisions the shared Google Cloud platform in Warsaw. Argo CD reconciles workloads on the K3s cluster, where Uchiva connects to Cloud SQL for PostgreSQL." >}}

### From a source commit to a deployment

1. **Build.** When a backend or web change lands on `main`, GitHub Actions tests the code, builds and smoke-tests the container, then publishes it to Artifact Registry.
2. **Promote.** The workflow opens an infrastructure PR pinning the image digest and source commit for the application and its background workloads.
3. **Deploy.** Once that PR merges, Argo CD reconciles the Kubernetes manifests on K3s. Schema changes run as a separate migration job under the migration role. [Publish workflow][publish-workflow] · [Example promotion PR][image-promotion] · [Argo CD configuration][argocd-source] · [Migration runbook][onboarding-runbook]

I use **OpenSpec** at both levels. Uchiva's local specs cover behavior like competing claims and undo. I check out `vhonta-dev/specs` locally and register it as a shared store for cross-project requirements. The Google Cloud migration linked an app proposal for preserving games and updating clients to a platform proposal for the runtime, database, ingress, and release process. The Terraform and Kubernetes manifests live in `infra`. [Uchiva's OpenSpec instructions][app-spec-workflow] · [Shared spec workflow][shared-spec-workflow] · [App migration proposal][app-migration-proposal] · [Platform onboarding proposal][shared-onboarding]

## Why I moved off Cloudflare

I used to record only who won because tapping a phone after each rally interrupted play. We tested the paired watches against the deployed backend early, using my Apple Watch and my wife's Samsung Galaxy Watch. Even with touch scoring, some taps took up to about ten seconds to register. The wait I felt was in the round trip through the phone and backend and back to the watch.

The Cloudflare path ran through a public Worker, a NestJS container, and a private HTTP gateway to D1, Cloudflare's SQLite-based database. A Durable Object relayed update hints. On Google Cloud, NestJS connects directly to PostgreSQL and serves the update stream itself. Later, returning a compact scoreboard in the point mutation also saved the phone a follow-up GET. Scoring felt immediate in play after the move. That was my experience of the end-to-end path across the two deployments. [Cloudflare-era architecture][old-architecture] · [Migration design][migration-design] · [Compact mutation response][pr170]

[repo]: https://github.com/vhonta-dev/uchiva
[architecture]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/ARCHITECTURE.md#L55-L73
[rules]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/game-rules.ts#L9-L41
[watch-spec]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/specs/watch-game-scoreboard/spec.md
[point-service]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/competitions.service.ts#L964-L1073
[claim-test]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/deploy/database.test.js#L1200-L1257
[point-tx]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/persistence/competitions.dao.ts#L1181-L1249
[history]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/specs/game-history/spec.md#L9-L70
[listener-test]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/deploy/competition-events-postgres.test.js
[infra-readme]: https://github.com/vhonta-dev/infra/blob/b089aba09cf73cedd26a6a68aff76b639e432a8b/README.md#L3-L14
[runtime]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/ARCHITECTURE.md#L1-L5
[database]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/ARCHITECTURE.md#L20-L35
[publish-workflow]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/.github/workflows/publish-image.yml#L37-L65
[image-promotion]: https://github.com/vhonta-dev/infra/pull/56
[argocd-source]: https://github.com/vhonta-dev/infra/blob/b089aba09cf73cedd26a6a68aff76b639e432a8b/scripts/gitops/render-application.py#L79-L98
[onboarding-runbook]: https://github.com/vhonta-dev/infra/blob/b089aba09cf73cedd26a6a68aff76b639e432a8b/docs/uchiva-onboarding-runbook.md
[app-spec-workflow]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/AGENTS.md#L7-L15
[shared-spec-workflow]: https://github.com/vhonta-dev/specs/blob/604933ec9a330d5376c29c2037bff3b49be7b5a1/README.md#L23-L40
[app-migration-proposal]: https://github.com/vhonta-dev/uchiva/pull/156
[shared-onboarding]: https://github.com/vhonta-dev/specs/pull/8
[old-architecture]: https://github.com/vhonta-dev/uchiva/blob/6980d9ae17e4589bf79fcdaea31a83fb092c9097/ARCHITECTURE.md
[migration-design]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-23-migrate-to-gcp/design.md
[pr170]: https://github.com/vhonta-dev/uchiva/pull/170
