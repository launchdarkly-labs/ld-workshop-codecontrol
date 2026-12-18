---
slug: progressive-rollout
id: ahgikh27bqd1
type: challenge
title: Progressive Rollout
teaser: Ramp Otto from a sliver of traffic to everyone, automatically.
notes:
- type: text
  contents: The beta testers like Otto. Time to release him to the world, but gradually.
    A progressive rollout ramps the flag up in stages while you watch real traffic
    move over.
tabs:
- id: ycj2k0qyxk2q
  title: LaunchDarkly
  type: browser
  hostname: launchdarkly
- id: hh5xkd3xeqnp
  title: ToggleWear
  type: service
  hostname: workstation
  port: 3000
- id: yfxtnhxyivc9
  title: Code Editor
  type: service
  hostname: workstation
  port: 8080
- id: mqks5zkazpuj
  title: Shell
  type: terminal
  hostname: workstation
  workdir: /opt/ld/codecontrol/app
difficulty: basic
timelimit: 900
enhanced_loading: null
---

# From beta to everybody

The Beta Testers have had Otto for a while and nobody's complained. Time to release him to everyone. But "everyone at once" is still a bad idea: if something's subtly wrong, you want it to hurt 10% of your traffic, not 100%.

A **progressive rollout** ramps a flag up automatically: LaunchDarkly serves the new variation to a growing percentage of contexts, stage by stage, on a schedule you set. Each visitor's experience is sticky — once someone's in, they stay in as the percentage grows.

One more thing changed: your shop now has traffic. We've turned on a stream of synthetic shoppers so the rollout has real contexts flowing through it — watch the [ToggleWear](#tab-1) server work in the background as they chat with Otto.

# Start the rollout

Go to the [LaunchDarkly](#tab-0) tab and open **release-otto**'s targeting view. The beta rule stays exactly as it is — beta testers keep Otto no matter what. The ramp happens on the **default rule**, which currently serves `false` to everyone else.

1. Click the default rule's **Edit** button and open its **Serve** dropdown. Alongside the plain variations you'll see the release strategies: **Manual percentage**, **Progressive rollout**, **Guarded rollout**, and **Experiment**.
2. Choose **Progressive rollout**. A panel unfolds with a green **Healthy** badge (LaunchDarkly has confirmed the flag is receiving evaluations), the **Target variation** `true`, and the schedule.
3. Leave **Target by** on the **user** context kind.
4. The default schedule is built for real life: four steps of **5%, 10%, 25% and 50%, each for 6 hours**, then 100%, a full day in total. For the lab, keep the percentages and shorten every step: change each **for** field to **1** and its unit from **hours** to **minutes**. The **Total duration** at the bottom should now read **4 minutes**.

   | Serve `true` to | For |
   |---|---|
   | 5% | 1 minute |
   | 10% | 1 minute |
   | 25% | 1 minute |
   | 50% | 1 minute |
   | then 100% | — |

5. Click **Review and save**. The dialog summarizes it as "Start release on default rule … 5 steps"; click **Save**.

![Configuring the progressive rollout](../assets/rel-07-progressive-config.png)

# Watch it ramp

Stay on the flag's targeting view. A **Release phase 1 of 1 · Releasing to Default rule** banner now sits at the top of the page, with a progress line through the steps (5%, 10%, 25%, 50%, 100%), the time passed and remaining, and a **Stop release** button you won't need.

Scroll down to the rules. The default rule is now wrapped in a **Release** banner ("progressively roll out from false to true by user") and tagged **In progress**. Under **Rollout**, the current step is highlighted with the split it's serving (`5% true · 95% false`) and the time the next step is due; the remaining steps are listed below it.

![The ramp in progress](../assets/rel-07-ramp-progress.png)

While it runs, two things worth doing:

1. Switch the [ToggleWear](#tab-1) tab to **Free user** and refresh now and then. Your browser session is one context among the crowd: you might get Otto at 10%, or not until 100%. That's bucketing — each context lands on one side of the percentage consistently, no flapping.
2. Notice what you're *not* doing: no deploys, no manual weight changes. The schedule advances by itself.

After the last stage, the default rule serves `true` — Otto is fully released. The beta rule is still there, now redundant but harmless (next month's beta feature will want it anyway).

# The catch

One honest observation before you click **Check**: the whole ramp, nothing was *watching*. If a broken version of Otto had shipped at 10%, the rollout would have marched on to 100% anyway unless a human noticed. Percentages limit the blast radius; they don't detect the blast.

That's the next lab: a rollout with a metric watching it, and an automatic rollback when the metric goes bad.

Click **Check** once the rollout is underway (or done), then **Next**.
