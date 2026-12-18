---
slug: segments
id: yym7qpy0oekj
type: challenge
title: Segments
teaser: Make your beta audience reusable.
notes:
- type: text
  contents: One targeting rule for one flag works, but your beta testers will be trying
    more than Otto. Segments make that audience something you define once and reuse
    everywhere.
tabs:
- id: xtxvmpw0dry5
  title: LaunchDarkly
  type: browser
  hostname: launchdarkly
- id: u0ijkkgdtxjw
  title: ToggleWear
  type: service
  hostname: workstation
  port: 3000
- id: u75hpwlp0igd
  title: Code Editor
  type: service
  hostname: workstation
  port: 8080
- id: xulh7mfhfn3k
  title: Shell
  type: terminal
  hostname: workstation
  workdir: /opt/ld/codecontrol/app
difficulty: basic
timelimit: 600
enhanced_loading: null
---

# One audience, many flags

Your beta rule works, but think ahead: next month ToggleWear ships three more features, all "beta users first." Copying the same `tier is beta` condition into every flag means that when the definition of "beta user" changes, you edit every flag and hope you found them all.

A **segment** is a reusable audience: you define who's in it once, and any number of flags can target it. Change the segment, and every flag targeting it updates instantly.

You'll create a "Beta Testers" segment, then re-point Otto's rule at it. Nothing changes for your users; everything changes for the next feature you ship. No code this time.

# Create the segment

Go to the [LaunchDarkly](#tab-0) tab.

1. In the left sidebar, under **Audiences**, click **Segments**.
2. Click **Create segment**.
3. For the name, enter:

   ```
   Beta Testers
   ```

   The dialog has two steps. Step 1 asks for the segment kind: choose **Rule-based segments** (the other kinds are lists of specific contexts and third-party syncs). Step 2 asks for details.
4. The key should read `beta-testers` — fix it if not. Add a description if you like, then click **Save segment**.
5. You land on the segment's targeting page with an empty **Rule 1** already open. Fill it in: leave **Context kind** on **user**, in **Attribute** choose

   ```
   tier
   ```

   leave **Operator** on **is one of**, and in **Values** type

   ```
   beta
   ```

   and press Enter. Leave **THEN include all targets** as it is.
6. Click **Save changes**, then **Save** in the confirmation dialog.

![The Beta Testers segment](../assets/rel-05-segment.png)

# Point the flag at the segment

Now the swap. Open the **release-otto** flag's targeting view.

A segment rule is its own kind of rule in LaunchDarkly, so you'll swap the old rule for a new one rather than edit it in place.

1. On **Rule 1** (your `tier is one of beta` rule), open the **⋮** menu and choose **Delete rule**.
2. Click **+ Add rule** and choose **Target segments**. The new rule reads **IF Context is in** with a **Segments** picker; choose **Beta Testers**.
3. In the rule's **Serve** dropdown, pick **true**. The default rule still serves **false**; leave it alone.
4. Click **Review and save**, then **Save**.

(That **⋮** menu also has **Convert to segment**, which builds a segment straight out of a rule's conditions. Handy once you know what a segment is, which is now.)

![The segment-based rule](../assets/rel-05-segment-rule.png)

# Confirm nothing broke

Switch to the [ToggleWear](#tab-1) tab.

1. As a **Beta user**, Otto is there.
2. As a **Free user**, he's gone.

Identical behavior, better plumbing: "who is a beta tester" now lives in exactly one place.

Click **Check**, then **Next** — a quick quiz to lock in what you've learned, and then we start rolling Otto out to everyone.
