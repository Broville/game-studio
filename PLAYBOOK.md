# Production playbook

## 1. Find a repeatable loop
Describe the action, consequence, reward, and next choice. Start with an engaging short session before building an enormous world or multiplayer infrastructure. State the baseline, player-facing objective, success measures and explicit non-goals in a milestone record.

## 2. Prototype selectively
Use the existing engine unless a measured limitation warrants another approach. Separate presentation from gameplay rules enough to test either without rewriting both. Add new art through concept, usable asset, and actual in-game preview. Keep previous approved assets and a reversible candidate.

## 3. Test like a player
- Launch and understand the first action without developer knowledge.
- Demonstrate a success, plausible failure, retry, and persistent progress where the game uses saves.
- Stress the mechanic and difficulty: can an idle or degenerate strategy win? Can a different intended strategy succeed? Are choices meaningful?
- On browser games, verify viewport reflow, input cancellation, simultaneous touches, and keyboard. Test supported controller mapping and distinguish simulated controller input from a physical test.
- On native games, verify exported builds, launch/input on the actual target platform, and save compatibility. Do not equate an export file with a verified playable release.
- Compare visual candidates with matched camera, timing and game state. Label each candidate and change; record direct device, resolution and performance evidence. Mention missing physical-device testing explicitly.

## 4. Release deliberately
Keep each project accountable for its approvals. Record the exact source revision, artifact checksum, licenses, test results, known limitations, and rollback revision. Isolate candidate output from live deployment. Verify actual release URL or executable after publishing; check unrelated routes/builds remain intact. A preview, source commit and successful deployment are different states.

## 5. Preserve learning
Version design decisions and test evidence beside project code. Distinguish proposed, accepted, rejected and superseded choices. Keep a tool registry with scope, upstream source, license, pinned version, prerequisites, test evidence and status. Review after milestones; retire duplicates and unproven tools rather than accumulating them. Use the shared skill directory for methods and leave individual project choices with the project.
