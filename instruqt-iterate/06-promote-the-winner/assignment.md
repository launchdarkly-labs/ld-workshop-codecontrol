---
slug: promote-the-winner
id: smyll2mfoysx
type: challenge
title: Promote the Winner
teaser: Ship the winning strategy to everyone.
notes:
- type: text
  contents: 'The experiment has an answer. In this challenge you''ll act on it: stop
    the iteration, name the winner, and serve it to every shopper.'
tabs:
- id: t0jkp9ydqkvo
  title: LaunchDarkly
  type: browser
  hostname: launchdarkly
- id: 22oryyqk9yc5
  title: ToggleWear
  type: service
  hostname: workstation
  port: 3000
- id: mqggkn3e0lll
  title: Code Editor
  type: service
  hostname: workstation
  port: 8080
- id: 9el6a4gjsqcv
  title: Shell
  type: terminal
  hostname: workstation
  workdir: /opt/ld/codecontrol/app
difficulty: basic
timelimit: 900
enhanced_loading: null
---

# Act on the answer

Back in the [LaunchDarkly](#tab-0) tab, open your experiment's **Results** tab. Once Personalized's **probability to beat Control** has crossed your threshold, the **Key takeaways** box says so in plain words: *Personalized is the winning variation*. If it still says there isn't enough data, let the shoppers vote for another few minutes (or switch to the [Shell](#tab-3) tab and run `python3 /opt/ld/codecontrol/traffic-generator/sabotage.py --target recs` to hurry them along; the burst shoppers click recommendations at the same rates as normal traffic, so they speed the answer up without tilting it).

**Shipping a winner** does two things at once: it stops the iteration, recording Personalized as the winner with your reason, and it changes the flag's default rule to serve Personalized to everyone. Experiment and flag stay in sync because they were never separate things.

1. Click **Stop** at the top of the experiment. A small **Ship** menu lists the variations, with **Personalized** marked **Winning**; click it.
2. The **Stop experiment** dialog restates the decision ("Personalized has a probability to be best ≥ 90%") and what will happen: 100% of user contexts on the default rule will be served **Personalized**. Enter a **Reason for stopping**:

   ```
   Personalized beat Bestsellers on recommendation engagement with >90% probability.
   ```

3. Type `test` in the environment confirmation box (LaunchDarkly asks you to confirm the environment name before changing a flag this way), then click **Stop experiment**.

![Shipping the winner](../assets/itr-06-ship-it.png)

# Confirm it

1. Open the **recommendations-strategy** flag's **Targeting** tab. The default rule serves **Personalized**. The experiment's allocation is gone; this is an ordinary flag again, with a decision behind it.
2. In the [ToggleWear](#tab-1) tab, refresh and click a few product cards. The carousel follows you now, for everyone.
3. Back on the experiment, the header reads **Stopped**, the summary names the **shipped variation**, and the **Results** tab is frozen at the moment you stopped. Six months from now, when someone asks why the carousel works this way, the answer is a link, not a memory.

# Why this beats the alternative

Compare to how this decision usually gets made: someone senior likes Personalized, it ships, and the team never finds out whether it helped. Here the shop made the call, you can prove it, and if you ever want to revisit it (a new strategy, a different season) you run another iteration. The flag never goes away; it's the switch the next experiment will use.

Click **Check**, then **Next**. One more lab, and it's the one where you stop making this decision at all.
