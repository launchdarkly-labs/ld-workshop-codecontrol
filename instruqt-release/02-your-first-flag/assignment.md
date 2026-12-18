---
slug: your-first-flag
id: yiouaqfob8qe
type: challenge
title: Your First Feature Flag
teaser: Create the flag that will control Otto's release.
notes:
- type: text
  contents: ToggleWear wants a chat widget named Otto, but nobody wants to ship him
    to everyone at once. Step one is creating the feature flag that will control his
    release.
tabs:
- id: lqdgsg7riify
  title: LaunchDarkly
  type: browser
  hostname: launchdarkly
- id: p7rzdy8fnysw
  title: ToggleWear
  type: service
  hostname: workstation
  port: 3000
- id: jbfkb3tgpurw
  title: Code Editor
  type: service
  hostname: workstation
  port: 8080
- id: tqqjp8gervik
  title: Shell
  type: terminal
  hostname: workstation
  workdir: /opt/ld/codecontrol/app
difficulty: basic
timelimit: 600
enhanced_loading: null
---

# Otto needs a flag

ToggleWear is adding Otto, a chat widget that helps shoppers with sizing and shipping questions. The code is nearly ready. What we're **not** going to do is deploy it and hope for the best.

A **feature flag** is a switch that controls whether a feature is on or off — without deploying code. Wrap Otto in a flag, and turning him on (or off, for everyone or just for some people) becomes a click in LaunchDarkly instead of a redeploy.

In this challenge you'll create that flag. No code yet; that's the next lab.

# Create the flag

Head to the [LaunchDarkly](#tab-0) tab. You're in your own sandbox project, created just for this session.

1. In the left sidebar, click **Flags** (under **Feature management**).
2. Click **Create flag**.
3. For the name, enter:

   ```
   Release Otto
   ```

4. LaunchDarkly generates the key `release-otto` from the name. **The key must be exactly `release-otto`** — the app's code will evaluate the flag by this key. If it shows anything else, fix it now; the key can't change after creation.
5. For the description, enter:

   ```
   Gates Otto, the ToggleWear chat widget.
   ```

6. Under **Variations**, leave the type on **Boolean** with its two variations, `true` and `false`. Below them the dialog spells out the defaults: serve `false` when the flag is off, and `true` when it's on. Keep that too; "off means hidden" is what makes the flag safe.
7. In the row of controls at the bottom of the dialog, click **All SDKs**. A small **SDK availability** panel opens. Make sure **Available on client-side SDKs** is checked (it is by default in a new project), then click away to close it. Otto's show/hide logic runs in the browser, and client-side SDKs can only see flags with this enabled.
8. Click **Create**.

![The create-flag dialog](../assets/rel-02-create-flag.png)

You'll land on the flag's page. Notice the big toggle: the flag exists, and it's **Off**. Otto stays hidden, exactly what we want until the code is wired up.

![The new flag, off](../assets/rel-02-flag-off.png)

# Check your work

Click **Check** to verify the flag. Then click **Next** — it's time to connect this flag to the app.
