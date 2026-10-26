---
slug: errors-in-context
id: gzhlnza1cm3q
type: challenge
title: Errors in Context
teaser: See the error attributed to the variation that caused it, then replay the
  session where it happened.
notes:
- type: text
  contents: An error count is a number. An error tied to a flag variation, with a
    replay of the shopper who hit it, is a diagnosis.
tabs:
- id: dipiqsizwqba
  title: LaunchDarkly
  type: browser
  hostname: launchdarkly
- id: mqruedzutuur
  title: ToggleWear
  type: service
  hostname: workstation
  port: 3000
- id: ygxwpyxjtqzs
  title: Code Editor
  type: service
  hostname: workstation
  port: 8080
- id: r5yd6guoym5d
  title: Shell
  type: terminal
  hostname: workstation
  workdir: /opt/ld/codecontrol/app
difficulty: basic
timelimit: 900
enhanced_loading: null
---

# From "an error" to "that error, for those shoppers"

Last lab you found a `KeyError` in the Errors list. Useful, but a traditional error tracker would have told you that much. The question that actually matters on release day is different: *is this error about the thing I just shipped?*

LaunchDarkly can answer that because the server plugin stamped every request trace with the flag evaluations that happened in it. When `/recommendations` evaluated `recommendations-strategy` and then threw, the exception and the evaluation landed in the same trace, so LaunchDarkly knows that error happened to a shopper who was served **Personalized**. No cross-referencing, no filtering by timestamp. The attribution is already there.

This lab is about looking, not building. There's nothing to paste.

# The flag's own monitoring view

In the [LaunchDarkly](#tab-0) tab, open the **recommendations-strategy** flag and click its **Monitoring** tab. A row of views sits under the environment selector: **Flag history**, **Releases**, **Errors**, **Logs**, **Traces**, **Sessions**.

1. Select **Errors**. The chart shows error volume over time, **coloured by flag variation**, with the flag's own changes marked along the top. Every bar of **'category'** errors is Personalized-coloured; Bestsellers has none. The table below lists the error (Event `'category'`, Type `KeyError`, State `Open`).
2. Click the error to open it. Under **Instance metadata**, click **Show custom attributes** and look for the `feature_flag` ones: the flag key, the context key of the shopper who hit it, and `feature_flag.result.value: "personalized"`.
3. Back on the Monitoring tab, select **Logs**. The server's own log lines (`recommendations user=... strategy=personalized viewed=rollout-tote`) are here too, grouped the same way. You didn't add logging; the plugin captured the app's existing `log.info` calls. (**Traces** is worth a glance as well: each `GET /recommendations` request is a trace, and the failed ones are flagged red.)

![Errors grouped by variation](../assets/obs-03-errors-by-variation.png)

Pause on what this view is telling you. If the question were "did the Personalized release cause errors?", you could answer it in one glance, and you could answer the opposite question just as fast: if errors had appeared under *both* variations, the release would be innocent and you'd look elsewhere.

# Watch it happen

Charts show you that it broke. Session replay shows you *what the shopper saw* when it broke.

1. Still on the **Monitoring** tab, select **Sessions**. Sessions are grouped by variation like everything else, and the table lists each one with its user key and browser. Yours is the Chrome session from a few minutes ago (sessions show up a minute or so after they're recorded).
2. Hover your session's row and click **View session replay**. The replay opens in a panel and starts playing at 4x. Watch yourself click the Rollout Tote and watch the carousel vanish. Scrub back and forth, or slow it down with the speed control.
3. Beside the player, open **Flag Evaluations**. It lists every flag this session evaluated, the value served and when: `recommendations-strategy` starts at `"bestsellers"` and switches to `"personalized"` the moment you saved the flag. Open **Traces** and you'll find the `/recommendations` requests this session made, including the failed ones.

![Replaying the moment the carousel vanished](../assets/obs-03-session-replay.png)

For a support ticket that says "recommendations sometimes don't show up," this is the difference between an afternoon of guessing and a thirty-second answer.

# Two honest observations

Before you move on, two things worth noticing about what you did *not* have to do:

- You never searched by time window, or correlated a deploy timestamp with a log line. The flag variation *is* the join key.
- Nobody filed a bug. The signal has been there since you shipped, waiting to be looked at. Which raises the real question for the rest of this track: *why is a human looking at all?*

Click **Check**, then **Next**. Next lab, you'll find the metric that answers "how bad is it?" with a number, and you'll undo this release the right way.
