---
title: "How a Single Table Tennis Point Became a Distributed Systems Problem"
description: "How Uchiva handles watch scoring, duplicate requests, and competing claims while keeping a shared score players can correct."
draft: true
tags: ["Uchiva", "Distributed Systems", "Engineering"]
---

The app we used before Uchiva could record individual points. In practice, we used it to record who won. Keeping a running score meant holding a phone and tapping it after every rally. Even a simple interaction gets annoying when you have to do it dozens of times during a game.

I built Uchiva, a free, open-source scoring app, to keep score from a watch and get back to playing. We tested the paired watches against the deployed backend from the beginning. I tried voice scoring on Wear OS, but it felt slow and background noise made the recordings hard to use. Touch was simpler to operate, yet some taps on the Cloudflare deployment still took up to about ten seconds to register. The delay I noticed was in the round trip from the watch through the phone to the backend and back. [Uchiva repository][repo] · [Eyes-free scoring proposal][eyes-free] · [Voice scoring removal][pr125]

Consider a game at 10–9. A rally is one exchange that can earn a point. In a game to 11, you also need a two-point lead to win, so one more point for the player ahead ends the game. A tap can change both the score and the result. If the tap was wrong, undo has to restore both. [Game rules][rules] · [Winning-point correction scenario][history]

## Give the player feedback before the save completes

Apple Watch sends the scoring command through its paired iPhone via Watch Connectivity. Wear OS uses the Wear OS Data Layer to reach its paired Android phone. The signed-in phone makes the HTTP request. Moving the tap to the wrist made it easier to reach, but the original watch UI still waited on that trip before it could show a saved score. [Paired watch architecture][architecture] · [Early Wear OS scoreboard][pr74] · [Eyes-free scoring implementation][pr104]

The watch can now show a provisional score based on its last saved snapshot and the point commands still pending locally. At 10–9, one tap can show 11–9 and produce a haptic while the command is on its way. The haptic acknowledges the gesture. The win celebration waits for a saved result. With one designated scorer, the watch can keep several points in order while the phone is briefly out of reach, then deliver them when it reconnects. If a point cannot be saved, the watch reconciles with the saved score. [Watch scoreboard requirements][watch-spec] · [Wear point queue][wear-queue]

A lost reply is where this becomes more than a UI change. Suppose the server saves 11–9, but the reply disappears on the way back to the watch. The watch still has a pending point. If it creates a fresh command on retry, the backend sees a different intent. Uchiva gives the point an `actionId` when it is first queued and sends the same ID and payload on retry. The database keys commands by game and action ID. A matching retry from the same actor returns the current saved state without counting the point again. If a fresh snapshot already contains that ID among its recent saved points, the watch removes the pending point from its local calculation. [Command uniqueness and point checks][point-sql] · [Retry handling][point-service] · [Duplicate-request test][duplicate-test] · [Watch reconciliation][apple-apply]

{{< mermaid >}}
sequenceDiagram
    participant W as Watch
    participant P as Paired phone
    participant A as Scoring API
    participant D as PostgreSQL
    W->>W: Queue point A and show provisional 11–9
    W->>P: Send point A
    P->>A: POST point A
    A->>D: Save command, score, and history
    D-->>A: Commit
    A-->>P: Saved 11–9
    P--xW: Reply lost
    W->>P: Retry point A with the same ID
    P->>A: POST the same point A
    A-->>P: Current saved score
    P-->>W: Confirm point A and clear it from the queue
{{< /mermaid >}}

## Two watches can disagree about the same rally

A stable action ID handles retries of one intent. Two players tapping their own watches generate two valid IDs. If both saw 10–9, the first player's claim could end the game at 11–9. The second player's claim could make it 10–10 and keep play going. An API that simply increments the score once for every new ID has no way to tell whether both taps describe the same rally. [Two-watch design][two-watch-design] · [Competing-claims integration test][claim-test]

In two-watch mode, each participant can claim only their own point. Their command carries the history version they saw, plus the version of the game's scoring mode. The server accepts at most one claim against the same saved history. In PostgreSQL, a transaction-scoped lock orders writes for the competition. The point write checks the current mode and history when it inserts the command, and records the point, scoreboard change, and any finish event in the same transaction. The second claim finds that the history has advanced and receives a conflict. [Two-watch requirements][two-watch-spec] · [Competition write lock][lock] · [Point predicate][point-sql] · [Point transaction][point-tx]

Here is an example of what the phone sends to `POST /api/competitions/:id/games/:gameId/points?view=scoreboard`. The two players' requests have different action IDs, but both can carry `expectedSequence: 20` if they started from the same saved 10–9. The sequence tracks game events, so the winning point can advance it again when the game records the finish. [Point endpoint][point-route] · [Request fields][dto] · [Point and finish events][point-tx]

```json
{
  "playerId": "053ec63f-7869-4ad0-9dbb-f0e452198b2e",
  "actionId": "e8f74dc8-65f7-486b-8ced-f060cb773caa",
  "expectedSequence": 20,
  "modeVersion": 1
}
```

This means a player can win the *next* rally, tap too quickly on a watch that still shows the old score, and see a conflict. The app asks the player to check the updated score. Automatically carrying that claim forward could give someone a second point for the previous rally. Each watch keeps at most one pending claim in this mode. If one watch drops out, the organizer can switch the same game to one scorer. The mode version makes an uncommitted command from the earlier mode ineligible even if the organizer switches back. [Watch scoring requirements][watch-spec] · [Mode changes and late claims][scoring-mode]

## Undo has to identify the point you meant

Go back to 11–9 and suppose the player ahead was awarded the point by mistake. Undo reopens the game at 10–9, clears the winner and end time, and makes the elapsed clock run from the original start again. Redo restores the result. If the other player scores after the undo, the old point is no longer available to redo. The recorded history keeps the original point and the correction, while replay shows the rallies that still count. [Correction scenarios][history] · [Correction projection and replay][correction-projection]

A hold on the watch can remove a point locally if it has never been sent. Once the watch has attempted delivery, it first has to find out what happened to that point. It can then undo the saved point if that exact command remains eligible. A server-side undo carries its own action ID for retries, the target point's ID, and the expected history version. If another device has advanced the history, the server refuses the old undo request. It also locks a game's result when a rematch has been saved or the competition has closed. [Watch undo flow][apple-undo] · [Wear undo flow][wear-undo] · [Server-side correction checks][correction-service]

This is also why a lower score can be newer. When the browser goes from 11–9 back to 10–9 after an undo, it should accept the newer history and show the game in progress. A client that treats a falling score or a reopened game as stale would show a winner after the point had been corrected. [Cross-device correction PR][pr73]

## Let the other screens recover from missed updates

The phone and browser follow the saved game through server-sent events (SSE), a one-way HTTP stream. When a game change advances its competition revision, PostgreSQL sends a notification on commit. NestJS uses that notification to send a refresh hint. A viewer can then read their authorized snapshot. Several hints can collapse into a single read, and a reconnect or a fallback refresh can recover the current score after a hint is missed. The competition revision tracks the freshness of that view. The game history sequence serves a different purpose when accepting a point or correction. [Live updates architecture][architecture] · [Notification trigger][pg-notify] · [SSE service][sse] · [Listener reconnect test][listener-test]

The paired phone also pushes compact snapshots to the watch while its screen is dimmed. A wake-up read still matters if the phone was unreachable or the watch missed an update. While that read is underway in two-watch mode, the watch can briefly hold a new gesture. If the snapshot comes back with a different history version, the watch drops the held claim and shows that the score changed. If the wait expires, the normal command path still checks the version on the server. [Wrist-down sync PR][pr206] · [Wake reconciliation design][wrist-design]

## What changed when I moved off Cloudflare

On Cloudflare, the phone reached a Worker that forwarded requests to the NestJS container. NestJS compiled queries for D1, Cloudflare's SQLite-based database, and sent them through a private HTTP gateway. A separate per-competition Durable Object relayed update hints. The long waits I felt were on a path that included the phone, backend, and database and then had to deliver the confirmation all the way back. After moving to Google Cloud, scoring felt immediate in play. That comparison covers the whole deployment and the client-to-server round trip. [Cloudflare-era architecture][old-architecture] · [Migration design][migration-design]

The move kept NestJS and the web app in one container on K3s and gave the API a direct connection to Cloud SQL PostgreSQL. It also replaced the Worker and Durable Object relay with revision notifications from PostgreSQL and SSE from NestJS. In a separate optimization, the phone started requesting the compact scoreboard in the point mutation's response. That eliminated a follow-up scoreboard GET from the successful scoring path. The HTTP call count is a concrete change in the protocol, independent of how fast either deployment felt during a game. [Migration implementation][pr157] · [Current live update architecture][architecture] · [Compact mutation response][pr170] · [Apple phone bridge changes][pr172] · [Android phone bridge changes][pr173]

The underlying setup is open source. Terraform in `vhonta-dev/infra` provisions the shared Google Cloud platform. K3s runs the workloads, and Argo CD reconciles the Kubernetes manifests in that repo. The app repo owns building and testing the image. When an eligible change lands on Uchiva's main branch, GitHub Actions can publish the image and open a separate PR in `infra` pinning the image digest and source revision. After that PR merges, Argo CD takes the reviewed manifests as the desired state. The image build and the decision to deploy it have separate histories, and a previous digest can be selected again when the database schema is compatible. [Infrastructure README][infra-readme] · [Image publishing workflow][publish-pipeline] · [Example promotion PR][image-promotion] · [Argo CD configuration][argocd-source]

## OpenSpec gave the application and infrastructure a shared contract

I used OpenSpec both in Uchiva and for the shared platform. The app repo holds behavior like who can score, which history version a claim needs, and how a second device should catch up. The two-watch change has a proposal, a design, scenario-level requirements, and a task checklist. One scenario is specific enough to turn straight into an integration test. Start both requests from the same saved state, send them together, and verify that exactly one point lands. [Two-watch OpenSpec change][two-watch-change] · [Concurrent claim test][claim-test]

For the platform, I keep a local checkout of `vhonta-dev/specs` registered as a shared OpenSpec store. It holds the cross-project requirements for Google Cloud, Terraform, Kubernetes, and delivery with Argo CD. The Uchiva migration proposal links to the platform's onboarding proposal. The app side owns preserving games, player identities, and client behavior through the move. The platform side owns the runtime, database enrollment, ingress, and release contracts the app relies on. The Terraform and deployment manifests that implement those contracts live in `infra`. [Uchiva's OpenSpec instructions][app-spec-workflow] · [Shared store workflow][shared-spec-workflow] · [App migration proposal][app-migration-proposal] · [Platform onboarding proposal][shared-onboarding]

## What the real devices made visible

We tested with my Apple Watch and my wife's Samsung Galaxy Watch. Running the paired setup against a deployed backend early made the wait between a gesture and a saved score obvious. Automated tests give a different kind of evidence. A Kotlin test can force a timeout and prove the same action ID is sent again. An integration test can send two claims concurrently and inspect the saved score. A physical watch can show whether the screen wakes on the first tap, whether the haptic is clear mid-game, and how long it takes to recover when the phone link drops. [Wear queue tests][wear-tests] · [Competing-claims test][claim-test] · [Staged Wear OS device checks][wear-trial]

The public OpenSpec checklists make the boundary visible. They record earlier staged device checks, while the later wrist-down change leaves one specific cross-platform scenario open. The test is to lower one player's wrist, have the other player score, then raise the watch and tap immediately. The feature can pass its build and unit checks while that paired-device case still needs verification. [Staged Apple device checks][apple-trial] · [Wrist-down verification checklist][wrist-trial]

At 10–9, the wearer needs to know whether the watch registered the gesture. The server needs enough context to tell a retry from a new claim and to decide whether that claim still applies. The other player needs to see which score was saved. Keeping those steps distinct lets Uchiva give quick feedback, recover when devices miss an update, and correct the rally the player actually meant to undo.

[repo]: https://github.com/vhonta-dev/uchiva
[eyes-free]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-13-eyes-free-wear-scoring/proposal.md
[pr125]: https://github.com/vhonta-dev/uchiva/pull/125
[rules]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/game-rules.ts#L9-L41
[history]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/specs/game-history/spec.md#L9-L70
[architecture]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/ARCHITECTURE.md#L55-L73
[pr74]: https://github.com/vhonta-dev/uchiva/pull/74
[pr104]: https://github.com/vhonta-dev/uchiva/pull/104
[watch-spec]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/specs/watch-game-scoreboard/spec.md
[wear-queue]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/android/wear/src/main/java/dev/vhonta/uchiva/wear/ui/PointQueue.kt
[point-sql]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/persistence/game-history.queries.ts#L151-L191
[point-service]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/competitions.service.ts#L964-L1073
[duplicate-test]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/deploy/database.test.js#L1793-L1811
[apple-apply]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/apple/Watch/WatchStore.swift#L618-L665
[two-watch-design]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-18-add-two-watch-scoring/design.md
[claim-test]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/deploy/database.test.js#L1200-L1257
[two-watch-spec]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/specs/competitions/spec.md#L723-L807
[lock]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/infrastructure/database/database.ts#L114-L129
[point-tx]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/persistence/competitions.dao.ts#L1181-L1249
[point-route]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/http/competitions.controller.ts#L282-L300
[dto]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/http/competition.dto.ts#L105-L140
[scoring-mode]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/specs/competitions/spec.md#L740-L777
[correction-projection]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/game-corrections.ts
[apple-undo]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/apple/Watch/WatchStore.swift#L276-L295
[wear-undo]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/android/wear/src/main/java/dev/vhonta/uchiva/wear/ui/WatchScoreboardState.kt#L840-L887
[correction-service]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/competitions.service.ts#L1188-L1288
[pr73]: https://github.com/vhonta-dev/uchiva/pull/73
[pg-notify]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/infrastructure/database/migrations/0003-competition-events.ts
[sse]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/competition-events.service.ts
[listener-test]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/deploy/competition-events-postgres.test.js
[pr206]: https://github.com/vhonta-dev/uchiva/pull/206
[wrist-design]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-29-sync-watch-scores-while-wrist-down/design.md
[old-architecture]: https://github.com/vhonta-dev/uchiva/blob/6980d9ae17e4589bf79fcdaea31a83fb092c9097/ARCHITECTURE.md
[migration-design]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-23-migrate-to-gcp/design.md
[pr157]: https://github.com/vhonta-dev/uchiva/pull/157
[pr170]: https://github.com/vhonta-dev/uchiva/pull/170
[pr172]: https://github.com/vhonta-dev/uchiva/pull/172
[pr173]: https://github.com/vhonta-dev/uchiva/pull/173
[infra-readme]: https://github.com/vhonta-dev/infra/blob/b089aba09cf73cedd26a6a68aff76b639e432a8b/README.md#L3-L14
[publish-pipeline]: https://github.com/vhonta-dev/uchiva/pull/190
[image-promotion]: https://github.com/vhonta-dev/infra/pull/56
[argocd-source]: https://github.com/vhonta-dev/infra/blob/b089aba09cf73cedd26a6a68aff76b639e432a8b/scripts/gitops/render-application.py#L79-L98
[two-watch-change]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-18-add-two-watch-scoring
[app-spec-workflow]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/AGENTS.md#L7-L15
[shared-spec-workflow]: https://github.com/vhonta-dev/specs/blob/604933ec9a330d5376c29c2037bff3b49be7b5a1/README.md#L23-L40
[app-migration-proposal]: https://github.com/vhonta-dev/uchiva/pull/156
[shared-onboarding]: https://github.com/vhonta-dev/specs/pull/8
[wear-tests]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/android/wear/src/test/kotlin/dev/vhonta/uchiva/wear/ui/PointQueueTest.kt#L181-L299
[wear-trial]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-13-eyes-free-wear-scoring/tasks.md#L91-L107
[apple-trial]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-17-add-apple-apps/tasks.md#L13-L41
[wrist-trial]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-29-sync-watch-scores-while-wrist-down/tasks.md#L19-L22
