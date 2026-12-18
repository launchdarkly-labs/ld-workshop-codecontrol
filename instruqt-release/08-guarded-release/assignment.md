---
slug: guarded-release
id: tyoqkk8q5tzi
type: challenge
title: Guarded Release
teaser: Ship Chatty Otto behind a guard that rolls back if things go wrong.
notes:
- type: text
  contents: There's a new, more talkative version of Otto ready to ship. Instead of
    hoping it's fine, you'll release it behind a guard that watches a real metric
    and rolls back automatically if the new Otto makes things worse.
tabs:
- id: u3mmmlcywfox
  title: LaunchDarkly
  type: browser
  hostname: launchdarkly
- id: ljxkvcp3kkeb
  title: ToggleWear
  type: service
  hostname: workstation
  port: 3000
- id: leoezmxb29yf
  title: Code Editor
  type: service
  hostname: workstation
  port: 8080
- id: dj31swvnsn57
  title: Shell
  type: terminal
  hostname: workstation
  workdir: /opt/ld/codecontrol/app
difficulty: basic
timelimit: 1200
enhanced_loading: null
---

# Meet Chatty Otto

Someone at ToggleWear decided Otto should have more *personality*. The new version — call him Chatty Otto — answers the same questions with three times the words and the occasional forklift anecdote. Maybe customers will love it. Maybe it'll drive them away. Opinions in the standup were split.

This is exactly the situation the last lab warned you about: a change that *might* be worse, ramping to production with nothing watching. This time, something will be watching.

Three things were prepared for you while this challenge loaded — go look at each:

1. **A new flag, `otto-style`** — in the [LaunchDarkly](#tab-0) tab, find it in the flags list. It's a multivariate flag with two variations, **Concise Otto** and **Chatty Otto**, currently serving Concise to everyone.
2. **A metric, `otto-response-latency`** — under **Measurement** in the left sidebar, click **Metrics**. A **metric** is a measurement your app reports to LaunchDarkly (a click, an error, a duration) so releases can be judged on data. This one tracks how many milliseconds Otto takes to answer, fed by a `track()` call in the server, and it counts *lower as better*.
3. **The wiring** — in the [Code Editor](#tab-2), peek at `server.py`. The style paste block now evaluates `otto-style`, and the tracking block reports each response's latency:

   ```python
   ld_client.track("otto-response-latency", context, metric_value=elapsed_ms)
   ```

   One more detail worth noticing: Otto "types" his replies, so longer replies genuinely take longer. Chatty Otto isn't rigged to fail. He's just slower, the way a rambling coworker is slower.

# How a guarded release works

A **guarded release** ramps a new variation to a growing share of traffic while LaunchDarkly's Release Guardian compares your metric between the new variation and the old one. It re-evaluates roughly every ten seconds using sequential statistical testing. If the new variation is significantly worse — a **regression** — LaunchDarkly can roll everyone back to the old variation automatically and notify you.

The synthetic shoppers from the last lab are still chatting away, so both variations will collect real latency samples.

# Ship Chatty Otto, guarded

In the [LaunchDarkly](#tab-0) tab, open **otto-style**'s targeting view.

1. Click the **default rule**'s **Edit** button. It serves **Concise Otto**.
2. Open its **Serve** dropdown and choose **Guarded rollout**. The panel that unfolds already shows a **Healthy** badge (evaluations are flowing) and has picked the *other* variation, **Chatty Otto**, as the **Target variation** — the one being released.
3. Under **Metrics to monitor**, click **Select metrics or metric groups**. In the picker, type `Otto` in the search box, click **Otto response latency**, then click **Apply**. (Notice it says "Seen less than a minute ago": the `track()` events are already arriving.)
4. The metric now sits in a small table with an **Auto rollback** column. Check its **Automatic rollback** box. This is the whole point — without it, a regression only *notifies* you.
5. Leave **Target by** on **user**. Change **Rollout duration** from the default **24 hours** to **1 hour**, the shortest preset; that's four 15-minute steps (5%, 10%, 25%, 50%) before 100%. You won't wait that long: the guard decides as soon as the data does.
6. Click **Review and save**, then **Save**.

![Configuring the guarded rollout](../assets/rel-08-guarded-config.png)

# Watch the guard work

A **Release phase 1 of 1 — Monitoring Default rule for regressions…** banner now sits at the top of the flag, with the step ladder and a countdown to the next step. Click **View details** to open the rollout's monitoring view: how many unique users have been served **Chatty Otto** so far, the **Otto response latency** tile charting the *difference* between Chatty and Concise (with its confidence interval), and the verdict line, which starts at "Not enough data" and moves to "No regressions detected so far" once the minimum sample is in.

![Monitoring the rollout](../assets/rel-08-monitoring.png)

While you wait, chat with Otto in the [ToggleWear](#tab-1) tab — if your session landed in the rollout, you'll notice he's gotten wordy, and a beat slower.

Detection needs samples, and lab traffic is modest. If you're presenting (or impatient), switch to the [Shell](#tab-3) tab and turn up the crowd:

```bash
python3 /opt/ld/codecontrol/traffic-generator/sabotage.py
```

That floods the shop with shoppers. It fakes nothing — every request measures Chatty Otto's real slowness; more traffic just means the statistics converge in minutes instead of an afternoon.

Then watch the flag page (reload it now and then; the banner doesn't always refresh on its own). When Release Guardian concludes the latency regression is real, it **rolls the release back on its own**: everyone returns to Concise Otto, and the rollout is marked as regressed and rolled back.

![Regression detected and rolled back](../assets/rel-08-rolled-back.png)

Confirm it in the shop: Otto's answers are short again. Nobody paged you. Nothing was decided by vibes at 2am. The guard measured, concluded, and reverted. That's the release safety net this track has been building toward.

Click **Check** (a rolled-back rollout counts — that's success, not failure), then **Next**. One more tool belongs on your belt: the blunt one.
