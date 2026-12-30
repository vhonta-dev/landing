---
title: "How a Single Table Tennis Point Became a Distributed Systems Problem"
description: "Engineering notes from Uchiva on responsive watch scoring, safe retries, and keeping a shared score correct when devices disagree."
draft: true
tags: ["Uchiva", "Distributed Systems", "Engineering"]
---

<!--
Editorial scaffold. Set the publication date and update the Knowledge index date label when ready to publish.
Personal scenes and conclusions belong to the author. The lost reply, competing claims, and
winning-point correction are illustrative examples. Code and spec links are pinned to public Uchiva main at
859ac07e62d31edc3516a633197642e17d938e45 (December 29, 2026).

Narrative throughline. The watch needs to respond before the next rally, while the shared record
needs enough context to tell a retry, a competing claim, and a correction apart. Keep returning
to what the wearer sees, what the backend knows, and what the other devices can safely show.
-->

## Between two rallies

<!-- AUTHOR NOTE: Before Uchiva, you used a simple app that recorded only who won. Start with that
workflow in your own words, then introduce live scoring through the illustrative 10–9 example. -->

- Give the reader just enough table tennis to follow the example. A rally is one exchange that can earn a point. In Uchiva's game-to-11 example, 10–9 is still in play and 11–9 ends the game because the winner leads by two. The next server also depends on the score. [Game rules][rules]
- Establish the documented design goal. A player needs to award the point, check the score or next server, and get back to playing. Introduce Uchiva in one sentence as a free, open-source scoring app. [Product principles][product] · [Repository and license][repo]
- Use one fictional score throughout. Start at 10–9 and follow the tap that appears to make it 11–9. Ask what that display tells the wearer, what the browser can safely show, and what changes when the other player also has a watch.

## From a shared score to a watch that responds locally

- **December 3–6.** The original Ping Pong scaffold already envisaged paired watches, voice, and a shared phone/web API. Android and web scoring against D1 came first. Ordered game history and undo/redo landed next, followed by the paired Wear OS scoreboard. The watch initially leaned on the saved score. [Initial README][initial] · [Android scoring PR #12][pr12] · [History PR #72][pr72] · [Corrections PR #73][pr73] · [Paired Wear OS PR #74][pr74] · [Confirmed snapshots PR #97][pr97]
- **December 7–17.** Voice scoring was tried on Wear OS. The eyes-free proposal records speech difficulties in a noisy hall and the friction of aiming at the watch and waiting for a round trip. Touch gestures and a local point queue shipped in #104. #125 later removed audio capture and processing once manual scoring covered the planned release flows. [Voice PR #76][pr76] · [Eyes-free proposal][eyes-free] · [Touch and queue PR #104][pr104] · [Voice removal proposal][voice-removal] · [Removal PR #125][pr125]
- **December 17 onward.** Apple Watch gained a paired scoring path. Two-watch mode then let each player claim their own points. That is the article's turning point. A faster display now had to coexist with a rule for deciding whether a new claim still applied to the score the player saw. [Apple Watch PR #135][pr135] · [Two-watch PR #141][pr141] · [Two-watch design][two-watch-design]

<!-- AUTHOR NOTE: Voice scoring felt slow during play, and noise in the playing area made the
recorded audio poor. Use this firsthand observation to describe the input problem in your own words. -->

## Where a point becomes official

- Trace the current path from Wear OS through the Android phone via the Wear OS Data Layer, or from Apple Watch through the iPhone via Watch Connectivity. The phone makes the authenticated API call. NestJS and PostgreSQL decide whether to save the command, and observers see authorized snapshots. The scoring watch computes its display from its last saved snapshot and the eligible pending points. [Architecture][architecture] · [Wear bridge][wear-bridge] · [iPhone bridge][iphone-bridge]
- Inside the PostgreSQL write, a competition-scoped transaction lock orders competing writes. A successfully inserted command leads to the scoreboard update and ordered history in the same transaction. The winning point can add a separate finish event. The current model keeps a saved scoreboard alongside the event history used to reconstruct rallies and corrections. [Point transaction][point-tx] · [History queries][point-sql] · [Scoped locking][lock] · [History requirements][history]
- Keep the cloud change to one paragraph or sidebar. In the D1 version, the early design used a per-competition Durable Object for SSE hints. The PostgreSQL migration moved live wake-ups to transactional `NOTIFY` and a dedicated `LISTEN` connection, while retaining HTTP writes and snapshot recovery. Discuss this only where it explains the evolution of scoring. [Early live-update design][early-sse] · [PostgreSQL migration PR #157][pr157] · [Notification trigger][pg-notify] · [Architecture][architecture]

**Suggested diagram.** One point from gesture to commit, with the lost-reply path. The optimistic display is local. The dashed notification path tells another device to read saved state.

{{< mermaid >}}
sequenceDiagram
    participant W as Scorer watch
    participant P as Paired phone
    participant A as NestJS API
    participant D as PostgreSQL
    participant B as Browser observer
    W->>W: Queue action A and show provisional 11–9
    W->>P: Send action A
    P->>A: POST point with action A
    A->>D: Save command, score, and history
    D-->>A: Commit and revision notification
    A-->>B: SSE revision hint
    B->>A: Read authorized snapshot
    A-->>B: Saved 11–9 and finished status
    A-->>P: Point accepted
    P--xW: Reply lost
    W->>P: Reconcile or resend action A
    P->>A: Read snapshot or retry the same action
    A-->>P: Saved state without a second point
    P-->>W: Confirm and remove the local overlay
{{< /mermaid >}}

## One retry and two competing claims

<!-- AUTHOR NOTE: You reported no scoring incidents to recount. Use these scenarios to explain
what the implementation handles. -->

- **Retry of the same point.** If the write committed but the reply vanished, the watch can resend the same `actionId`. The backend stores commands by game and action ID, checks the recorded actor and request, and returns saved state for a matching retry. Reusing the ID for a different payload yields a conflict. The watch can also use recent committed action IDs in a snapshot to remove a confirmed point from its local overlay. A haptic can accompany local input, while the result and win celebration depend on confirmation. [Server action handling][point-service] · [Duplicate-request test][duplicate-test] · [Wear outbox][wear-queue] · [Apple reconciliation][apple-apply]
- **A different action against the same score.** In two-watch mode, imagine both players claiming the next rally while looking at the same 10–9. They create different action IDs. Each can claim only their own point, and each submits the same expected game history version. One commits. Once history advances, the other gets `409 RALLY_ALREADY_RECORDED`, then reconciles. The server orders claims against saved history. It cannot observe the rally, and a stale claim could be a genuinely later rally entered before the device caught up. [Two-watch spec][two-watch-spec] · [Point predicate][point-sql] · [Competing-claims test][claim-test]
- Explain the four fields in the context of those two cases. `actionId` identifies an intent across retries. `expectedSequence` carries the snapshot's game `historyVersion` for two-watch claims and saved corrections. `modeVersion` fences commands made before a change in scoring authority. The competition revision tells viewers when newer saved state may be available. [Point and correction DTOs][dto] · [Point predicate][point-sql] · [Ready and change events][sse]
- **Trade-off to explore.** A designated scorer can queue points in order during an interruption. In two-watch mode each watch permits one pending claim, tied to the version the player saw. Replaying a different claim automatically against the newer score could count the same rally twice. If one watch drops, the organizer can explicitly switch the same game to one scorer and check any uncertain rally before play continues. [Two-watch design][two-watch-design] · [Watch scoreboard spec][watch-spec] · [Scoring mode and late delivery rules][scoring-mode]

**Suggested snippet.** An illustrative HTTP request body for a two-watch claim. The actual request goes to `POST /api/competitions/:id/games/:gameId/points?view=scoreboard`. Reuse the full payload for a retry of the same intent. A different player's claim has its own `actionId` even if both devices saw the same version. [Controller][point-route] · [DTO][dto]

```json
{
  "playerId": "053ec63f-7869-4ad0-9dbb-f0e452198b2e",
  "actionId": "e8f74dc8-65f7-486b-8ced-f060cb773caa",
  "expectedSequence": 20,
  "modeVersion": 1
}
```

<!-- The numbers and IDs are illustrative. A game history version is an event sequence.
A winning point or correction can append more than one event. -->

## Undo changes the result as well as the score

- Use the game's documented 11–9 example. Undo of the winning point reopens play at 10–9, clears the winner and end time, and lets the elapsed timer continue from the original start. Redo restores the result. A new point after undo clears the redo branch. The score can go down while both the history and competition revisions advance. [Game history scenarios][history] · [Correction projection and replay][correction-projection]
- Show the three possible paths for a held Undo gesture. A point known to be unsent can be removed from the local queue. A point with an uncertain reply must be reconciled first. A committed point can be corrected while eligible by naming its exact command ID and the expected history version. The server checks authorization and current eligibility again. A saved rematch or closed competition locks corrections, and reopening can also conflict with another active game. [Apple hold gesture][apple-undo] · [Wear point queue][wear-queue] · [Wear correction reconciliation][wear-undo] · [Correction service][correction-service] · [Correction write guard][correction-sql]
- Briefly explain the two-watch permission rule if needed. The organizer can correct either side's latest eligible action. The other participant is limited to their own latest eligible claim and their own undo when redoing. [Correction targets][correction-projection] · [Two-watch spec][two-watch-spec]
- **Suggested visual.** Use a three-row table to show how the score can go down as the history version rises. Show 11–9 as finished, then 10–9 as in progress, then 11–9 as finished again. Put `targetId` and `expectedSequence` on the undo arrow if using a diagram.

## Let viewers catch up, including a watch with its screen dimmed

- Explain SSE in one sentence as a server-to-client HTTP stream. The stream tells the browser or phone that a saved view may have changed. The client reads an authorized snapshot and treats its revision as the basis for what it renders. The service coalesces updates. On PostgreSQL listener reconnect it sends a revisionless `ready` to prompt reconciliation, while an initial SSE connection can give a revision that lets an already-current client skip a fetch. Foreground fallback reads help recover missed notifications. [Event service][sse] · [Browser live hook][web-live] · [Android competition stream][android-live] · [iPhone watcher][iphone-live]
- Give one concrete latency optimization. After #170 and the phone updates, `?view=scoreboard` lets the point mutation return the compact saved scoreboard in the same HTTP response, removing the usual follow-up scoreboard GET from the phone's write path. Count the HTTP calls and leave end-to-end timing for measured evidence. [API and web PR #170][pr170] · [Apple PR #172][pr172] · [Android PR #173][pr173] · [Contract test][contract-test]
- Give one example where stale state blocked progress. #206 added compact snapshots through the paired phone while the watch is dimmed. Wear OS uses a message and a Data Layer data item. Apple uses Watch Connectivity application context and an immediate message when reachable. The watch can absorb a valid update silently and keep its gesture input disabled while dimmed. If a two-watch wake read is needed, a bounded guard can hold a gesture briefly. If the read finds history advanced, the watch drops the held gesture and prompts the player to check the changed score. If the guard times out, the normal claim path and its server checks still apply. The phone still needs to receive updates. The design calls out the suspended iPhone connection as a limit. [Wrist-down PR #206][pr206] · [Wrist-down design][wrist-design] · [Wear wake logic][wear-wake] · [Apple wake logic][apple-wake]
- **Optional detail for the trade-off section.** The architecture describes the queue as persisted before display. The source shows a narrower guarantee at this revision. Apple updates the visible outbox before its serialized async disk write finishes and waits for persistence before sending. Wear enqueues with `SharedPreferences.apply()` and commits the attempted queue entry before first relay. If discussing crash safety, distinguish an immediately displayed point from one known to be on disk or at the server. [Apple queue and persistence][apple-queue] · [Apple persistence implementation][apple-persist] · [Wear queue][wear-queue] · [Wear storage][wear-storage]

## What the tests establish and what happened on hardware

<!-- AUTHOR NOTE: Your physical pair was your Apple Watch and your wife's Samsung Galaxy Watch.
Attribute the device pair to your experience. The public checklist separately records the status of
specific scenarios. Add device models, app builds, or results only if you have them. -->

| Evidence | Example to use | Limit of the evidence |
| --- | --- | --- |
| Unit tests and fakes | Wear tests exercise ordered delivery, a timeout and retry with the same ID, and a read that already includes the in-flight point. Shared Swift tests cover queue restart, one pending two-watch claim, and the original score version. [Wear tests][wear-tests] · [Swift tests][swift-tests] | These demonstrate software behavior under supplied inputs. Whether a gesture or haptic is clear mid-play needs observation. |
| Integration tests and emulators | PostgreSQL tests race distinct claims, send the same ID concurrently, and force a real listener reconnect. The earlier Chrome/Android emulator rehearsal scored a winner on the phone, undid it on web, and redid it on the phone. [Claims][claim-test] · [Retries][duplicate-test] · [Listener test][listener-test] · [Corrections PR #73][pr73] | The fixtures and emulator rehearsal exercise specific paths. Paired-radio and operating-system lifecycle behavior need hardware runs. |
| Historical staged checks | The archived Wear trial records owner-confirmed hardware verification, including walking out of phone range, undo of an unsent point, and rollback. The later initial Apple companion checklist marks locked-iPhone, wrist-down, and staged cross-platform checks complete. [Wear trial][wear-trial] · [Apple verification][apple-trial] | Quote the checks as recorded, and ask for notes before publishing timing, battery, or gesture-error numbers. These checks cover earlier changes. |
| Dedicated two-watch and wake follow-ups | The archived two-watch checklist leaves the mixed-watch claim, reconnect, takeover, and same-platform smoke items open. The later wrist-down checklist still has the end-to-end lower-wrist, remote point, raise-and-tap scenario open. [Two-watch verification][two-watch-trial] · [Wrist-down verification][wrist-trial] | The author identified the hardware pair. Results for these specific scenarios still need confirmation. |

- Optional example if it supports the author's testing lesson. #177 reports that optimized Android release bundles lost app discovery resources even though system-level pairing worked. Rebuilt bundles passed the new artifact checks. The PR left physical scoring verification on the Play build pending. [Release discovery PR #177][pr177]

## What I would do differently

<!-- AUTHOR: Write the conclusion in your own words. Pick one trade-off you would keep, one you
would revisit, and what you would measure or test earlier. Return to the difference between recording
the winner after play and recording each rally during play. -->

- Candidate reflection topics. Where did immediate local feedback justify the queue and reconciliation code? Which mode or background case carried the most complexity? Would you keep the phone relay and introduce a shared protocol test harness earlier, or change another boundary first? These are prompts for the author's judgment.

## Open questions for the author

1. What did you want to know during play that the old winner-only app couldn't tell you?
2. Which of the later two-watch and wrist-raise scenarios did you try on your Apple Watch and the Galaxy Watch? Are there results or build details you want to include?
3. Which architectural compromise would you keep if you started again, and which would you change first?

[repo]: https://github.com/vhonta-dev/uchiva
[product]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/PRODUCT.md#L9-L39
[rules]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/game-rules.ts#L9-L41
[initial]: https://github.com/vhonta-dev/uchiva/blob/621b20317aed75ddfad0b6b71b0e15b0bdfcf1b0/README.md
[pr12]: https://github.com/vhonta-dev/uchiva/pull/12
[pr72]: https://github.com/vhonta-dev/uchiva/pull/72
[pr73]: https://github.com/vhonta-dev/uchiva/pull/73
[pr74]: https://github.com/vhonta-dev/uchiva/pull/74
[pr76]: https://github.com/vhonta-dev/uchiva/pull/76
[pr97]: https://github.com/vhonta-dev/uchiva/pull/97
[pr104]: https://github.com/vhonta-dev/uchiva/pull/104
[pr125]: https://github.com/vhonta-dev/uchiva/pull/125
[pr135]: https://github.com/vhonta-dev/uchiva/pull/135
[pr141]: https://github.com/vhonta-dev/uchiva/pull/141
[pr157]: https://github.com/vhonta-dev/uchiva/pull/157
[pr170]: https://github.com/vhonta-dev/uchiva/pull/170
[pr172]: https://github.com/vhonta-dev/uchiva/pull/172
[pr173]: https://github.com/vhonta-dev/uchiva/pull/173
[pr177]: https://github.com/vhonta-dev/uchiva/pull/177
[pr206]: https://github.com/vhonta-dev/uchiva/pull/206
[eyes-free]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-13-eyes-free-wear-scoring/proposal.md
[voice-removal]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-17-remove-voice-scoring/proposal.md
[two-watch-design]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-18-add-two-watch-scoring/design.md
[two-watch-spec]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/specs/competitions/spec.md#L723-L807
[scoring-mode]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/specs/competitions/spec.md#L740-L777
[watch-spec]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/specs/watch-game-scoreboard/spec.md
[architecture]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/ARCHITECTURE.md#L55-L73
[early-sse]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-04-competition-live-updates/design.md
[pg-notify]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/infrastructure/database/migrations/0003-competition-events.ts
[lock]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/infrastructure/database/database.ts#L114-L129
[point-tx]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/persistence/competitions.dao.ts#L1181-L1249
[point-sql]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/persistence/game-history.queries.ts#L151-L191
[point-service]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/competitions.service.ts#L964-L1073
[point-route]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/http/competitions.controller.ts#L282-L300
[dto]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/http/competition.dto.ts#L105-L140
[history]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/specs/game-history/spec.md#L9-L70
[correction-projection]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/game-corrections.ts
[correction-service]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/competitions.service.ts#L1188-L1288
[correction-sql]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/persistence/game-history.queries.ts#L211-L245
[sse]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/backend/src/competitions/competition-events.service.ts
[web-live]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/web/src/pages/competitions/model/use-competition-live.ts
[android-live]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/android/mobile/src/main/java/dev/vhonta/uchiva/mobile/ui/competitions/CompetitionScreenState.kt#L387-L440
[iphone-live]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/apple/iPhone/Competitions/CompetitionStore.swift#L69-L158
[wear-bridge]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/android/mobile/src/main/java/dev/vhonta/uchiva/mobile/data/watch/WatchScoreboardBridge.kt
[iphone-bridge]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/apple/iPhone/Watch/PhoneWatchBridge.swift
[wear-queue]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/android/wear/src/main/java/dev/vhonta/uchiva/wear/ui/PointQueue.kt
[wear-storage]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/android/wear/src/main/java/dev/vhonta/uchiva/wear/data/PendingWatchCommand.kt#L32-L77
[wear-undo]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/android/wear/src/main/java/dev/vhonta/uchiva/wear/ui/WatchScoreboardState.kt#L840-L887
[wear-wake]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/android/wear/src/main/java/dev/vhonta/uchiva/wear/ui/WatchScoreboardState.kt#L244-L349
[apple-queue]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/apple/Watch/WatchStore.swift#L258-L274
[apple-undo]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/apple/Watch/WatchStore.swift#L276-L295
[apple-wake]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/apple/Watch/WatchStore.swift#L331-L385
[apple-apply]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/apple/Watch/WatchStore.swift#L618-L665
[apple-persist]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/apple/Watch/WatchStore.swift#L850-L870
[wrist-design]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-29-sync-watch-scores-while-wrist-down/design.md
[duplicate-test]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/deploy/database.test.js#L1793-L1811
[claim-test]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/deploy/database.test.js#L1200-L1257
[listener-test]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/deploy/competition-events-postgres.test.js
[contract-test]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/deploy/watch-scoreboard-contracts.test.js
[wear-tests]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/android/wear/src/test/kotlin/dev/vhonta/uchiva/wear/ui/PointQueueTest.kt#L181-L299
[swift-tests]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/apps/apple/Tests/UchivaCoreTests/WatchTests.swift#L58-L126
[wear-trial]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-13-eyes-free-wear-scoring/tasks.md#L91-L107
[apple-trial]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-17-add-apple-apps/tasks.md#L13-L41
[two-watch-trial]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-18-add-two-watch-scoring/tasks.md#L28-L32
[wrist-trial]: https://github.com/vhonta-dev/uchiva/blob/859ac07e62d31edc3516a633197642e17d938e45/openspec/changes/archive/2026-12-29-sync-watch-scores-while-wrist-down/tasks.md#L19-L22
