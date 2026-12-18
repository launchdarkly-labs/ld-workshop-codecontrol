---
slug: auto-remediation
id: ekgxy655h1c3
type: challenge
title: Auto-Remediation
teaser: Set up an adaptive trigger so a detected regression heals itself.
notes:
- type: text
  contents: A guarded release protects you while you ramp. This challenge protects
    you after. When the error signal goes bad in production, LaunchDarkly flips the
    flag back for you.
tabs:
- id: f1ma0pmac24r
  title: LaunchDarkly
  type: browser
  hostname: launchdarkly
- id: yj2qbqgjgdlb
  title: ToggleWear
  type: service
  hostname: workstation
  port: 3000
- id: ffhcyrkkdixh
  title: Code Editor
  type: service
  hostname: workstation
  port: 8080
- id: 4s1xel4db5yh
  title: Shell
  type: terminal
  hostname: workstation
  workdir: /opt/ld/codecontrol/app
difficulty: basic
timelimit: 1200
enhanced_loading: null
---

# After the release is over

A guarded release has a blind spot by design: it only watches while the rollout is ramping. Once a variation reaches 100% and monitoring ends, nothing is looking at it anymore. And production doesn't stop changing. A dependency degrades, a catalog import adds a product with a missing field, traffic shifts to a code path nobody tested. The feature that was healthy on release day starts failing on day thirty, and the only safety net left is a human reading a dashboard.

An **adaptive trigger** closes that gap. You attach it to a flag rule and tell it: watch this metric, and if it crosses this threshold, switch the rule to this variation. LaunchDarkly then evaluates the metric continuously, for as long as the trigger exists, and when it fires, the flag changes and the people you named get an alert. It's the kill switch from the Release track, with LaunchDarkly's hand on it instead of yours.

This lab you'll arm one, then release Personalized to 100% the plain way, and let the trigger catch it.

# Arm the trigger

In the [LaunchDarkly](#tab-0) tab, open **recommendations-strategy**'s **Targeting** tab. The banner from the last lab is still at the top ("Default rule rolled back automatically…"), and the default rule serves **Bestsellers**, where the guard left it. Nothing to stop or clean up.

1. Under the **default rule**, click **+ Add adaptive trigger**. A dialog opens.
2. Leave **Source** on **LaunchDarkly hosted metrics** and click **Select a metric**. It's the same metric picker you used for the guarded rollout: search for `HTTP error` and click **User HTTP error rate (OpenTelemetry)**. A trigger takes one metric, so the picker closes as soon as you choose it.
3. Under **Threshold**, leave **Type** on **Constant** and **Condition** on **Above**, and set **Alert threshold** to:

   ```
   5
   ```

   That means "more than 5% of users hitting an error." Change **Alert window** from **30 minutes** to **1 minute**, the shortest option. (The **Advanced threshold settings** hold a cooldown and an evaluation delay; leave them.)
4. Under **Switch variation to**, pick **Bestsellers**. The dialog defaults to the *other* variation, Personalized, which is the opposite of what you want. The summary line should now read: *When User HTTP error rate (OpenTelemetry) exceeds 5 over 1 minute → serve Bestsellers*.
5. (Optional) Under **Notification settings**, click **Add notification** and add yourself.
6. Click **Add**. The trigger saves immediately (no review step) and appears as a line under the default rule, with a pencil to edit it and an **×** to remove it.

![The armed adaptive trigger](../assets/obs-07-trigger-config.png)

Nothing has changed for shoppers yet. The trigger is watching a flag that currently serves the safe variation, and the error rate is zero. That's the right order of operations: arm the safety net, *then* release.

# Release Personalized, the plain way

1. Edit the **default rule** and change the served variation to **Personalized**. No guarded rollout this time; just the variation.
2. Click **Review and save**.

You've now done the thing this track opened with, a plain release of a buggy variation to everyone. The difference is what's standing behind it.

# Let it heal

The synthetic shoppers are browsing, a third of them view the Rollout Tote, and every one of those on Personalized now generates an error. The **User HTTP error rate** climbs past 5% within a minute or two of traffic. If you want to hurry it along:

```bash
python3 /opt/ld/codecontrol/traffic-generator/sabotage.py --target recs
```

Then watch two places:

1. The flag's **Targeting** tab. When the trigger fires, the default rule flips itself back to **Bestsellers**; with a one-minute window and the shoppers at full tilt that takes a minute or two. Reload the tab to see it, and check the **Monitoring → Flag history** view: the change was made by the trigger, not by a person.
2. **Observability → Alerts** in the left sidebar. The alert is listed as **Recommendations Strategy: adaptive trigger (Bestsellers)** with status **Alerting**. Open it: the **Adaptive triggers** section spells out the action that ran ("recommendations-strategy will serve Bestsellers in Test"), and **Alert history** records when it fired.

![The trigger fired](../assets/obs-07-trigger-fired.png)

Confirm it in the [ToggleWear](#tab-1) tab: click the **Rollout Tote**. The carousel stays. Nobody flipped anything. The system noticed, decided, and reverted.

One more thing: the alert page has a **Remediate with Vega** section. Vega is LaunchDarkly's AI agent, and with auto-remediation enabled it investigates an alert the moment it fires, correlating the error spike with the flag change and pointing at the missing `category` field. The trigger heals the *symptom* by flipping the flag; Vega can draft the *fix*. It's off in this sandbox, but both start from the same instrumented signal.

# Three safety nets

Step back and look at what ToggleWear has now:

| When | What watches | What happens |
|---|---|---|
| **During a release** | A guarded rollout | Regression detected, release rolled back |
| **After a release** | An adaptive trigger | Threshold crossed, variation switched |
| **Any time** | You, with the kill switch | Off, now |

The first two are the kill switch with the waiting removed. Both need the same two ingredients you built in this track: a flag around the behavior, and an honest signal about whether it's working. Instrument once, and every flag you own can defend itself.

Click **Check** (the check confirms the trigger is armed; whether it has fired yet is up to the shoppers), then **Next** for the wrap-up.
