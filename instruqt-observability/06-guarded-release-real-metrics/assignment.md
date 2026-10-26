---
slug: guarded-release-real-metrics
id: fmldohbizyei
type: challenge
title: Guarded Release on Real Metrics
teaser: Guard the personalized rollout on the real error signal you built, and watch
  it roll back.
notes:
- type: text
  contents: 'Same guard as the Release track. Different signal: this time it watches
    an error metric produced by your own instrumentation.'
tabs:
- id: cw9mwjx1onry
  title: LaunchDarkly
  type: browser
  hostname: launchdarkly
- id: 8y4ncwapppr2
  title: ToggleWear
  type: service
  hostname: workstation
  port: 3000
- id: rqnr6a628pon
  title: Code Editor
  type: service
  hostname: workstation
  port: 8080
- id: bcjbmhsapsyo
  title: Shell
  type: terminal
  hostname: workstation
  workdir: /opt/ld/codecontrol/app
difficulty: basic
timelimit: 1200
enhanced_loading: null
---

# Same guard, real signal

In the Release track you shipped Chatty Otto behind a **guarded release**: LaunchDarkly ramped the new variation up gradually, watched a metric, and rolled back on its own when the metric regressed. You're about to do the exact same thing to the Personalized strategy, and the mechanism is identical, so this lab goes fast.

What's different is the metric. Last time the guard watched `otto-response-latency`, a number the app reported with a hand-written `track()` call. This time it watches **User HTTP error rate**, a metric LaunchDarkly generated from the instrumentation you added two labs ago. Nothing in the app knows this metric exists. The guard is watching the real error behavior of the service, not a signal someone remembered to emit.

The bug is still in Personalized, by the way. Nobody's fixed it. That's fine. Let's find out whether the guard catches it.

# Re-release Personalized, guarded

In the [LaunchDarkly](#tab-0) tab, open **recommendations-strategy**'s **Targeting** tab. The default rule serves **Bestsellers**, where you left it.

1. Click the **default rule**'s **Edit** button, open its **Serve** dropdown and choose **Guarded rollout**. The panel picks the *other* variation, **Personalized**, as the **Target variation**.
2. The **Healthy** badge next to the heading is the health check: the flag is receiving evaluations from `user` contexts, which has been true for a while thanks to the synthetic shoppers.
3. Under **Metrics to monitor**, click **Select metrics or metric groups**, search for `HTTP error`, click **User HTTP error rate (OpenTelemetry)**, then **Done**.
4. In the metric table that appears, check the **Automatic rollback** box. Without it the guard only notifies.
5. Leave **Target by** on **user**; it must match the metric's analysis unit, which you read last lab. (You'll notice a `request` context kind in that list now; it comes from the instrumentation and isn't what the metric counts.) Change **Rollout duration** from **24 hours** to **1 hour**, the shortest preset.
6. Click **Review and save**, then **Save**.

![Guarding the Personalized release](../assets/obs-06-guarded-config.png)

# Watch the guard work

A **Release phase 1 of 1 — Monitoring Default rule for regressions…** banner appears at the top of the flag. Click **View details** for the monitoring view: how many unique users have been served **Personalized** so far, and a tile for **User HTTP error rate (OpenTelemetry)** charting the *difference* between the new variation and the original. The shaded band is the confidence interval; for a lower-is-better metric, a regression is called the moment that whole band sits above zero. The verdict line starts at "Not enough data" until a minimum sample is in on both sides. (The view doesn't refresh itself; reload it now and then.)

![Monitoring the rollout](../assets/obs-06-monitoring.png)

Two things make this converge quickly here. Every synthetic shopper now browses the carousel, and about a third of them view the Rollout Tote, so the error rate on Personalized is large and steady, not subtle. And LaunchDarkly re-evaluates roughly every ten seconds. Still, it needs a minimum sample on each side before it will decide anything. If you're presenting (or impatient), switch to the [Shell](#tab-3) tab and turn up the crowd:

```bash
python3 /opt/ld/codecontrol/traffic-generator/sabotage.py --target recs
```

That floods the carousel with shoppers, half of them viewing the tote. It fakes nothing: every error is the real bug firing, and the only thing you're accelerating is the statistics.

Then watch the metric tile. When the band clears zero, the tile flags a **regression**, and because you checked automatic rollback, LaunchDarkly **rolls the release back**: the default rule returns to **Bestsellers**, the rollout is marked regressed and rolled back, and the flag's maintainer is notified.

![Regression detected, rolled back](../assets/obs-06-rolled-back.png)

Confirm it in the [ToggleWear](#tab-1) tab: click the **Rollout Tote**; the carousel stays. Then look at the **Monitoring** tab's **Errors** chart one more time. The Personalized bar shows exactly how many shoppers were exposed during the ramp, and it stops cold at the rollback. That's the blast radius of this release, and it was bounded by a machine, not by whoever happened to be watching the dashboard.

# Why this is the better guard

Compare the two guarded releases you've run:

| | Release track (Otto) | This lab (carousel) |
|---|---|---|
| Metric | `otto-response-latency` | **User HTTP error rate** |
| Where it came from | A `track()` call you pasted | Generated from the server plugin's traces |
| What it can miss | Anything you didn't think to track | Nothing that fails a request |

The first kind of metric is only as good as the developer's imagination on the day they wrote it. The second kind watches the service itself. Once an app is instrumented, *every* release of *every* flag can be guarded on error rate and latency with zero extra code.

Click **Check** (a rolled-back rollout counts as success), then **Next**. One gap remains: a guard protects you while a release ramps. What protects a feature that's already at 100% when the world changes under it?
