# The Looper: Live Caddie Beta — Factor Golf research checkpoint

Date: 2026-11-14
Status: Public-source research only; no video frames/transcript successfully retrieved; no local PC test or code changes.
Related video: https://youtu.be/4aLuMKul3Sw
Video title resolved via YouTube page: **The Looper: Live Caddie Beta**.

## Critical distinction: which Looper?
The video is linked by the creator **u/Due-Reflection1043** in their r/Golfsimulator app announcement, describing **The Looper / Every club has a truth**, with the URL **thelooper.golf**. This is not evidence that the similarly named **Parity Golf AB / Looper Golf** iPhone application is the same product. Do not conflate them.
- Creator discussion: https://www.reddit.com/r/Golfsimulator/comments/1ucw10w/built_an_app_or_tool_post_it_here/
- Earlier public project releases: https://github.com/bpgpitt10/nova-v0/releases
- Exact demo: https://www.youtube.com/watch?v=4aLuMKul3Sw

## What the creator actually disclosed
- Direct automatic capture from GSPro without CSV files after each practice session.
- Club trends, stock vs pure strike readings, and per-club confidence.
- Live-caddie beta announcement and an example of per-club dispersion-aware club and aiming advice ("8i ... high confidence ... miss right ... aim left-center").
- Technical explanation in comment reply: incoming launch-monitor raw fields go to GSPro, GSPro produces simulated results (carry, total, offline, peak height) in a **local log file**, and creator reads **that log**.
- Creator also reports using **OpenGolfCoach** to *estimate* club-delivery data from ball-only measurements when measured club data are absent. These derived outputs are not directly measured.
- Creator said they were developing a separate **GSPro bridge/helper** for future community reuse; whether that bridge was ever published separately is not yet verified.
- Historical GitHub release v0.9.0 bundled a helper named **SimRead** with Practice Range capture and OpenGolfCoach enrichment. The GitHub release is older than the reported Live Caddie beta; do not claim it supplies pre-shot telemetry.

## Crucial unproven capability
The live demo/product claim is encouraging, but public creator comments and video *title alone* do **not** prove whether real-time **pre-shot pin yardage, target distance, elevation, lie, wind, aim point or club selection** are taken from a structured data feed, GSPro's window/HUD, local game files, or manual input.

Factor Golf's requirement is automatic, source-labeled **pre-impact** caddie advice from current GSPro round state, not merely historical performance. The actual video was not watched frame-by-frame or transcribed via available tools, so no assertions about its precise on-screen behavior are verified here.

## Other independent technical evidence
An open-source GSPro companion demonstrates that **pre-shot GSPro HUD** visibly contains distance to pin, elevation and wind information at real shot setups and supplies screenshot fixtures for parsing. This supports a **separate read-only targeted visual fallback** if reliable structured pre-shot fields cannot be found. Do not repeat Factor Golf's earlier brittle whole-screen screenshot/club OCR approach as source of shot data.

- Code and documentation: https://github.com/jjmerri/gspro-shotcast
- Screen/test fixture provenance: https://github.com/jjmerri/gspro-shotcast/blob/main/data/screens/SOURCES.md

GSPro's official UI guide documents displayed pre-shot pin distance, pin elevation relative to the ball, wind, current selected club, minmap target and lie, but display is **not evidence of a public API**.
- https://gspro.gitbook.io/gspro-knowledge-base/in-game-information/in-game-user-interface

## Engineering investigation path
1. Verify whether **The Looper's** GSPro bridge is publicly released, licensed and documented. Do not install or execute third-party binary artifacts on Halliseum without security/reproducibility review.
2. Compare documented GSPro local shot/round records against existing Factor Golf read-only monitor and coach parser. The old `src/` remains the accepted v0.8.14 baseline.
3. Investigate machine-readable **pre-shot** course, aim, wind and elevation sources, including source timing and changes **before a shot**. Inability to read these from logs is not proof they are nonexistent.
4. If structured pre-shot source unavailable, prototype a bounded, validated read-only HUD region monitor separately from post-shot collection. Require confidence, layout-version QA and no speculative club suggestions.
5. Keep feasibility gate separate: don't claim it reads pre-shot **elevation** or **aim changes** automatically until verified on Halliseum, including GSPro V4 if installed.
6. Do not ask Josh for routine log exports, installs or screenshots; use an authorized desktop development agent where available and request Josh only for real physical swing validation.

## Checkpoint truth
Video identity and original developer: **found**.
Creator's logged-shot technique: **documented in Reddit comments**.
Real-time pre-shot extraction method: **not established**.
Video audiovisual content: **not directly accessed**.
GitHub/Factor Golf production code: **unchanged**.
