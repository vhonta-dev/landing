---
title: "How a Single Table Tennis Point Became a Distributed Systems Problem"
description: "How Uchiva saves a point from a paired watch and deploys to Google Cloud with Terraform, K3s, and Argo CD."
draft: true
tags: ["Uchiva", "Distributed Systems", "Engineering"]
---

Uchiva is a free, open-source table tennis scorekeeper for watches, phones, and browsers. Apple Watch sends points through its paired iPhone using Watch Connectivity. Wear OS uses the Wear OS Data Layer to reach its paired Android phone. The signed-in phone sends the point to a shared NestJS API, which saves the score and game history in PostgreSQL. [Uchiva repository][repo] · [Scoring architecture][architecture]

{{< figure class="technology-stack" src="uchiva-technology-stack.svg" width="420" height="133" alt="Uchiva technology stack: NestJS, PostgreSQL, Google Cloud, Terraform, GitHub Actions, K3s, Argo CD, and OpenSpec." >}}

{{< figure class="detail-schematic" src="uchiva-runtime-schematic.svg" width="420" height="252" alt="Apple Watch sends points via iPhone and Wear OS via Android. Their phones use the NestJS API, which saves the score and history to PostgreSQL. PostgreSQL notifies the API after a commit. The web dashboard receives SSE hints and reads saved snapshots over HTTP." >}}

## What happens when you tap

At 10–9, one more point for the player ahead wins a game to 11. The watch can show 11–9 and vibrate as soon as it queues the tap. The win celebration waits for the server to confirm the result. If the reply goes missing after the save, the watch can retry the same action ID and get back the saved score. [Game rules][rules] · [Watch scoreboard requirements][watch-spec] · [Point retry handling][point-service]

{{< figure class="detail-schematic" src="uchiva-scoring-schematic.svg" width="420" height="202" alt="At 10–9 the watch queues point A and shows a provisional 11–9. The paired phone forwards point A to NestJS, which commits the score. The reply is lost. Retrying point A with the same action ID returns the saved 11–9 with one point counted." >}}

Two watches can also submit *different* claims from the same score. Each claim carries the game history version the player saw. PostgreSQL serializes scoring writes per competition, so the first valid claim advances history and the second gets a conflict. Undo uses an exact point ID and the expected history version. Undoing the winner reopens the game at 10–9 even as the history version advances. [Competing claims test][claim-test] · [Scoring transaction][point-tx] · [Correction rules][history]

Phones and browsers receive a server-sent event when their view may have changed, then fetch an authorized snapshot. PostgreSQL sends the revision notification when the transaction commits. A viewer that misses a notification can catch up from a fresh snapshot after reconnecting. [Live updates architecture][architecture] · [Listener reconnect test][listener-test]

## How Uchiva runs on Google Cloud

Terraform in `vhonta-dev/infra` provisions the shared Google Cloud platform in Warsaw. K3s, a lightweight Kubernetes distribution, runs the workloads. Traefik routes HTTPS to a single container that serves both the NestJS API and the React dashboard. The API connects directly to Cloud SQL for PostgreSQL, with separate runtime and schema-migration roles. [Infrastructure repository][infra-readme] · [Application runtime][runtime] · [Database architecture][database]

{{< figure class="detail-schematic" src="/images/plates/infra-schematic.svg" width="420" height="221" alt="Terraform provisions the shared Google Cloud platform in Warsaw. Argo CD reconciles workloads on the K3s cluster. K3s pulls Uchiva's image from Artifact Registry, and the app connects to Cloud SQL for PostgreSQL." >}}

### From a source commit to a deployment

{{< figure class="detail-schematic" src="uchiva-deployment-schematic.svg" width="420" height="188" alt="GitHub Actions builds and tests the image from Uchiva main and publishes it to Artifact Registry. The workflow opens an infrastructure pull request pinned to the digest. After merge, Argo CD reconciles the K3s deployment, which pulls that image." >}}

1. **Build.** When a backend or web change lands on `main`, GitHub Actions tests the code, builds and smoke-tests the container, then publishes it to Artifact Registry.
2. **Promote.** The workflow opens an infrastructure PR pinning the image digest and source commit for the application and its background workloads.
3. **Deploy.** Once that PR merges, Argo CD reconciles the Kubernetes manifests on K3s. Schema changes run as a separate migration job under the migration role. [Publish workflow][publish-workflow] · [Example promotion PR][image-promotion] · [Argo CD configuration][argocd-source] · [Migration runbook][onboarding-runbook]

## How I use OpenSpec

OpenSpec is an open-source workflow for specifying changes with coding agents. The current requirements live in `openspec/specs/`. A proposed change has its own folder with the motivation, proposed requirements, design, and task list. The agent implements from that list. Once the work is verified, the accepted requirements can be synced into the current specs and the change archived. [OpenSpec getting started][openspec-start]

`openspec init` sets up workflows for the tools you select. OpenSpec supports Codex, Google Antigravity, Claude Code, Cursor, Gemini CLI, GitHub Copilot, and others. We used Codex for some changes and Antigravity for others. Both can work from the same files in Git. [Supported tools][openspec-tools]

Uchiva keeps product requirements in its own repo. My proposal for hold-to-undo on Wear OS and its implementation live there. I register a local checkout of `vhonta-dev/specs` as a shared OpenSpec store for changes that span application and infrastructure. [Wear OS proposal][wear-undo-proposal] · [Wear OS implementation][wear-undo-implementation] · [Shared spec workflow][shared-spec-workflow]

{{< figure class="detail-schematic" src="uchiva-openspec-schematic.svg" width="420" height="230" alt="Uchiva keeps app specs in its repository and platform specs in a shared store. An OpenSpec change folder records the proposal, spec changes, design, and tasks. The coding agent implements the change. Review and tests verify it before accepted specs are synced and the change is archived." >}}

### One request to save the point and return the score

1. **Specify.** After a successful point write, the phone used to make a second request for the watch scoreboard. Zoriana's optimization proposal called for an opt-in `?view=scoreboard` response that returns the saved scoreboard from the write itself. Older clients could keep using the default response. [Uchiva optimization proposal][watch-optimization]
2. **Implement and test.** The API PR added the response and checked it against a separate scoreboard read. It also checked that a stale undo still returned a conflict. The iPhone and Android bridges switched to the new response. [API and tests][pr170] · [iPhone and Apple Watch][apple-optimization] · [Android and Wear OS][android-optimization]
3. **Release.** I pinned the tested server image by digest in `infra`. That PR also enabled the daily housekeeping CronJob, which landed separately under the shared platform proposal. When I archived the scoring change, its task list still showed the outstanding live checks across device combinations. [Shared platform proposal][platform-optimization] · [CronJob PR][housekeeping-job] · [My release PR][optimization-release] · [Archived checklist][optimization-checklist]

## Why I moved off Cloudflare

I used to record only who won because tapping a phone after each rally interrupted play. We tested the paired watches against the deployed backend early, using my Apple Watch and my wife's Samsung Galaxy Watch. Even with touch scoring, some taps took up to about ten seconds to register. The wait I felt was in the round trip through the phone and backend and back to the watch.

The Cloudflare path ran through a public Worker, a NestJS container, and a private HTTP gateway to D1, Cloudflare's SQLite-based database. A Durable Object relayed update hints. On Google Cloud, NestJS connects directly to PostgreSQL and serves the update stream itself. Scoring felt immediate in play after the move. That was my experience of the end-to-end path across the two deployments. [Cloudflare-era architecture][old-architecture] · [Migration design][migration-design]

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
