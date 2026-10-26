# OPERATOR-CHECKLIST-observability.md

Per-challenge verification items for **Track 2 / Observability** (`instruqt-observability/`). Run **after** Claude Code authors the track. Because this track leans on the newest LaunchDarkly surfaces (the observability SDK and auto-remediation), several items below are higher-risk than in Release — verify them early.

---

> **Status (2026-10-26):** the whole Observability track was played end to end as a learner, with every LaunchDarkly UI step clicked directly in the sandbox project, every paste applied, every Check passed and every quiz answered. The UI-specific steps in every `assignment.md` were rewritten to match the live product and all `VERIFY` markers were resolved; the `assets/*.png` placeholders were replaced with real screenshots from that play. Findings, fixes and timings are in `DECISIONS.md` under "Full human-style play of all three tracks" (2026-10-26). The items below remain useful as a regression checklist for future UI drift; treat them as verified as of that date unless noted inline.

---

## Cross-cutting items

- [ ] **Live-fire end-to-end smoke test** against a fresh sandbox: bootstrap → materialize the post-Release baseline → click through every challenge → solve every challenge → confirm every check passes. Time each challenge.
- [x] **Track-level `setup-workstation` timing** — measured **46 s** in the first live play (2026-10-19), inside the ~60 s budget; pre-baking not needed.
- [ ] **Confirm the baseline** a cold learner lands in: Otto shipped and rolled out, SDKs wired, the recommendations carousel present, the personalized-strategy bug intact (not accidentally fixed).
- [ ] **Confirm no tracing-waterfall / log-search / general-APM content leaked in** — scope is release-scoped observability only. Session replay IS in scope, but only as flag-scoped evidence (the Sessions chart on the flag's Monitoring tab and one replay of the broken carousel); confirm 03 doesn't drift into a general session-analytics tour.
- [ ] **VM image re-bake** picks up `launchdarkly-observability` in the venv, the two vendored browser plugin bundles, the `instruqt-*/` directories (the Observability setup calls Release solve scripts from `/opt/ld/codecontrol/instruqt-release/`), and the traffic unit's `EnvironmentFile=-/opt/ld/traffic.env`.
- [ ] **Traffic profile** — challenge 02's setup switches the generator to the `recs` profile (one shopper/sec, every shopper browses, ~35% view the Rollout Tote). Confirm the error volume on Personalized is visible within a minute and not so high the storefront log is unreadable; tune `terraform/lib/traffic.sh` if needed.

## Per-challenge verification

For each challenge: confirm UI labels against the live UI; capture screenshots into `instruqt-observability/assets/`; add image references at the right beats; complete the lab; click Check (expect pass); solve from fresh and re-check; fail one assertion to confirm the `fail-message` helps.

### 01 Welcome-recap
- [ ] Recap accurately reflects the materialized baseline (four flags, Otto on, carousel on Bestsellers, traffic running). Copy reads cleanly for a learner who did NOT just finish Release.
- [ ] Confirm the Telemetry pages are visible (even if empty) before any observability data exists, as the tour claims.

### 02 Instrument for errors
- [ ] **Server paste**: after replacing the SDK-setup block, confirm the service reloads cleanly (`journalctl -u togglewear`) and `/healthz` reports `"observability": true`. Startup is slower with the plugin (OpenTelemetry init); note how long.
- [ ] **Browser paste**: confirm the vendored UMD globals are `Observability.default` / `SessionReplay.default` as the paste assumes, and that `serviceName` / `tracingOrigins` are accepted option names (VERIFY markers in the assignment). Check the browser console for plugin errors after refresh.
- [ ] Ship Personalized via the default rule (plain change), click the Rollout Tote, and confirm the `KeyError: 'category'` appears under **Telemetry → Errors** with a Python stack trace. Capture the latency from click to visible.
- [ ] Confirm the sidebar section is named **Telemetry** and that Errors / Sessions / Alerts live under it (01 and 02 prose depend on it).
- [ ] No separate ingest key is needed (Phase 0 finding) — confirm nothing else had to be configured for data to arrive.
- [ ] Screenshots: `obs-02-first-error.png`.

### 03 Errors in context
- [ ] Verify the UI where errors are attributed to a flag/release/variation; confirm the `personalized` variation is identifiable as the source.
- [ ] **Session replay:** confirm the browser plugins record sessions in the sandbox, that the flag's **Monitoring → Sessions** chart groups them by variation, and that opening a session shows the carousel disappearing plus the **Flags** subsection listing the `personalized` evaluation. Capture the recording-to-visible latency.
- [ ] Confirm the privacy setting chosen for the lab (text must be readable in the replay for the demo to land) and that nothing sensitive is on the page.
- [ ] Confirm the exploratory/reflective steps still make sense given the view's actual shape.
- [ ] Screenshots: error attributed to the release; the session replay at the moment the carousel vanishes.

### 04 Release monitoring
- [ ] **Autogenerated metrics**: confirm they appear on the Metrics list with the `autogenerated` tag (first live play: none existed after ~2 min of Personalized traffic, so measure the real latency), capture their exact display names and keys (the assignment's table uses the doc names: User HTTP error rate, User HTTP 5XX response rate, User non-HTTP exception rate, Average/P95/P99 request latency), and how long after the first trace they appear.
- [ ] Confirm the check's filter (`tags contains ["autogenerated"]`) matches them on the live API. If autogenerated metrics never materialize in sandbox projects, switch to the fallback in `PHASES-observability.md` Phase 0 §3 (learner-created custom conversion metric + one `track()` paste) and re-author 04/06/07.
- [ ] Confirm the metric detail page's **View → Events** path and that events carry the variation.
- [ ] Confirm whether any per-variation metric readout exists outside an active guarded rollout; adjust the "Read release health per variation" section if the Monitoring tab is the only place (VERIFY marker).
- [ ] Confirm the revert step (default rule → Bestsellers) makes the carousel survive a Rollout Tote click.
- [ ] Screenshots: `obs-04-autogen-metrics.png`.

### 05 Quiz — release health
- [ ] Confirm exactly one correct answer per question; renders without artifacts.

### 06 Guarded release on real metrics
- [ ] Verify the guarded-rollout flow on the default rule: change to Personalized → Serve → **Guarded rollout** → health check → metric picker offers **User HTTP error rate** → **Automatic rollback** → Target by `user` → duration. Capture the health-check states and the shortest duration offered.
- [ ] Confirm the regression fires from the `recs` traffic profile alone within a presenter-friendly window (10 contexts per variation minimum; checks every ~10 s), and that `sabotage.py --target recs` forces it faster. Note times.
- [ ] Confirm the rollback reverts the default rule to Bestsellers and the carousel survives a tote click.
- [x] Solve-on-skip for 06: decided 2026-10-20 — the solve sets the default rule back to Bestsellers (post-rollback state); guarded rollouts are UI-only, so Skip→Check fails honestly, like Release 08 and 07.
- [ ] Confirm the `assignment.md` intro and closing table make the "same mechanism, real signal this time" point clearly.
- [ ] Screenshots: `obs-06-guarded-config.png`, `obs-06-monitoring.png`, `obs-06-rolled-back.png`.

### 07 Auto-remediation  — HIGHEST RISK
- [ ] **Adaptive triggers** (Phase 0's finding, operator-confirmed entitlement): verify **Add adaptive trigger** appears under the default rule and the form matches the assignment: Source → **LaunchDarkly hosted metrics** → User HTTP error rate (+ Analysis unit `user`); Threshold → Constant / Above / value / Alert window; Switch variation to → Bestsellers; Add.
- [ ] **Capture the option values** for Alert window, Cooldown, and Evaluation delay, and the unit the threshold field shows for this metric (the assignment uses `5`, meaning 5%). Adjust the prose numbers.
- [ ] Confirm a trigger can be added while the rule serves Bestsellers and then the rule changed to Personalized without disturbing the trigger (the lab's arm-then-release order).
- [ ] **Time the heal**: from the Personalized save to the automatic switch back, with the `recs` profile and with `sabotage.py --target recs`. The phase plan targeted 60–90 s; if the smallest alert window makes that impossible, reword the "within a minute or two" sentences.
- [ ] Confirm the fired trigger appears under **Telemetry → Alerts** and how the change is attributed in the flag's history.
- [ ] If 06's rollout is still monitoring when 07 starts, confirm the **Stop monitoring** instruction is correct (or that a rolled-back rollout needs nothing).
- [ ] If the account has Vega, confirm it shows up on the trigger's alert; otherwise soften the Vega sentence.
- [ ] Confirm the check (`GET …/adaptive-triggers?resourceKind=flag&resourceKey=…`) passes with a UI-created trigger, and that Skip → Check fails as designed (solve materializes the healed state only).
- [ ] Alternative source to try if the hosted-metric source is awkward: **Errors** with a filter on the flag key, which alerts once per matching open error.
- [ ] Screenshots: `obs-07-trigger-config.png`, `obs-07-trigger-fired.png`.

### 08 Wrap-up
- [ ] Recap reads cleanly; the release-time-guard vs. post-release-remediation contrast lands; transition to Iterate works.
- [ ] Final quiz questions have exactly one correct answer.

---

## How to mark progress

Tick items as `[x]` when verified. Capture per-item gotchas inline. Given the newness of the observability SDK and auto-remediation, note any doc/product drift prominently so it can feed back into `DECISIONS.md`. When all per-challenge items are ticked and the smoke test passes, Observability is ship-ready.
