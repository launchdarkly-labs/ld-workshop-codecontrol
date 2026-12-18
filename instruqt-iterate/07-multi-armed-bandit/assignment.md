---
slug: multi-armed-bandit
id: xvxx9xdosxgx
type: challenge
title: Multi-Armed Bandit
teaser: Hand the decision to a bandit that routes traffic to whichever strategy is
  winning.
notes:
- type: text
  contents: An experiment gives you one answer at one moment. A multi-armed bandit
    keeps answering, shifting traffic toward the leader as the data changes.
tabs:
- id: ihfir8mo7kpt
  title: LaunchDarkly
  type: browser
  hostname: launchdarkly
- id: lyyfdekvltp7
  title: ToggleWear
  type: service
  hostname: workstation
  port: 3000
- id: folwtrxp2tte
  title: Code Editor
  type: service
  hostname: workstation
  port: 8080
- id: ucdmmu9uoplw
  title: Shell
  type: terminal
  hostname: workstation
  workdir: /opt/ld/codecontrol/app
difficulty: basic
timelimit: 1200
enhanced_loading: null
---

# When the answer keeps changing

You ran an experiment, got an answer, and shipped it. For most decisions that's the right shape. But some decisions never settle: which strategy wins might change with the season, the catalog, or who's shopping today. Re-running an experiment every month is a lot of ceremony for a question the data could answer continuously.

A **multi-armed bandit** is an experiment that acts on its own results. It starts by splitting traffic evenly, measures the same metric, and then, on a schedule you choose, **reallocates traffic toward the variation most likely to be best**. The leader gets most of the shoppers; the others keep a small share so the bandit notices if they catch up. Statisticians call this balancing *exploitation* against *exploration*; LaunchDarkly implements it with Thompson sampling. You don't have to pick a winner, and you don't have to stop it.

# Build the bandit

In the [LaunchDarkly](#tab-0) tab, open **Multi-armed bandits** (under **Experimentation** in the left sidebar).

1. Click **Create multi-armed bandit**. A short dialog asks for a name and a goal.
2. Name it:

   ```
   Recommendations strategy bandit
   ```

3. Enter the goal:

   ```
   Keep routing shoppers to whichever recommendation strategy is currently winning on engagement.
   ```

4. Click **Create**. The bandit's **Design** tab opens; its banner lists what's required: **Flag**, **Treatments**, **Metric**, **Update frequency**. The form will feel familiar after the experiment.
5. Under **Flag or config**, click **Find a flag or config by name or key** and pick **Recommendations Strategy**. As before, that fills in the **Targeting rule** (the **Default Rule**), **Randomize by** (**user**), and the **Variations split** (50/50).
6. Under **Audience allocation**, set **Variation served to user contexts outside this multi-armed bandit** to **Personalized** (the current winner; nobody is outside, since you'll include everyone) and keep **100%** of contexts in the bandit.
7. **Update frequency**: type `1` in the **Every … hour(s)** box (it starts empty and accepts 1 to 24; left empty, the bandit would update every 24 hours). This is how often the bandit re-reads the results and shifts the split; the preview on the right updates to *re-allocated every 1 hour*.
8. Under **Metric**, click **Find a metric by name**, search for `Recs` and click **Recs engagement**. This picker has no Done button; press **Esc** (or click outside it) to close it, and the metric appears in the table. (Mind the picker's **+ Create** button, which opens a new-metric dialog you don't need.)
9. Leave the starting **Variations split** equal.
10. Scroll up. The banner now reads **Ready to start: Multi-armed bandit design is complete**. Click **Save**, then **Start**, then **Start multi-armed bandit** in the dialog. The header reads **Running · Iteration 1** (reload the page if it doesn't update on its own).

![Designing the bandit](../assets/itr-07-mab-design.png)

# Read it, and know what happens next

Open the bandit's **Results** tab.

1. **Cumulative exposures** shows how many shoppers each variation has received over time. Right now it's two lines climbing together: the bandit starts with an even split.
2. **Key takeaways** says *Hang tight* until there's enough data, then names the variation most likely to be best. **Cumulative results** below it tags the **Leading variation** and shows each variation's **probability to be best**, conversion rate, conversions and sample size. Expect the first few minutes to wobble (with a few dozen shoppers a side, either strategy can lead for a while); as the samples build, Personalized pulls ahead, just as it did in the experiment. **Historical results** stays empty until the first hourly reallocation.
3. On the flag's **Targeting** tab, the default rule is wrapped in a **MULTI-ARM BANDIT** block showing the current traffic allocation, the same way the experiment showed up.

![The bandit's first results](../assets/itr-07-mab-results.png)

Here's the part you won't see inside this lab: the shortest update frequency is **one hour**. At the top of each hour the bandit re-reads the results and hands the leading variation a share of traffic equal to its probability to be best. Personalized's exposures line steepens, Bestsellers' flattens, and nobody touched the flag. If Bestsellers ever started winning, say the catalog changed and Personalized's picks got worse, the next update would route shoppers back without anyone filing a ticket. A bandit is a decision that keeps making itself, on a schedule you chose.

# Experiment or bandit?

| | A/B experiment | Multi-armed bandit |
|---|---|---|
| Traffic split | Fixed for the iteration | Reallocated toward the leader on a schedule (hourly at the fastest) |
| Ends when | You stop it and ship a winner | Never has to; stop it when a variation reaches ~99% |
| Best for | Learning *whether* and *by how much*, with a clean read | Optimizing continuously when the cost of showing the loser is real |
| What you give up | Shoppers keep seeing the loser until you act | A less precise estimate of the losing variations |

The experiment taught you Personalized is better and by roughly how much. The bandit stops you from ever having to re-learn it.

Click **Check** once the bandit is running, then **Next** for the wrap-up.
