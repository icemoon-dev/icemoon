# Building flows

A flow is an ordered list of steps that runs against one device. You build it by dragging actions from the toolbox, or by recording yourself doing the task once and editing what lands.

## Steps

Steps fall into a few families.

**Touch** — tap, double tap, long press, swipe, scroll, pinch. Targets can be a screen position or a UI element, and element targeting is what makes a flow survive a layout change. A tap on "the button labelled Save" keeps working when the button moves; a tap on coordinates does not.

**Typing** — text entry through the device's own keyboard. Smart typing handles the awkward cases: fields that reformat as you type, numeric keypads, and layouts that shift mid-entry.

**Apps** — open, close, wait for a screen to appear.

**Waiting** — a fixed pause, or waiting until a particular element or screen shows up. Prefer the second: fixed sleeps are either too short on a slow day or wasted time on a fast one.

**Flow control** — conditions, loops, labels, and jumps. Covered below.

**Network** — an HTTP step to call your own endpoint mid-flow, sending data out or pulling parameters in.

## Variables

Variables let one flow do different work on each run or on each device.

Reference them with `${name}` anywhere a step accepts text. They come from several places:

- values you set explicitly in a step
- the accounts table, referenced per field
- data lists, which advance one row per iteration
- results captured from the screen
- generated values, such as a fresh password

Variables set during a run stay in memory for the rest of that run, so a value captured in step 3 is available in step 20.

## Data lists

A data list is a table attached to the flow. On each pass the flow takes the next row and exposes its columns as variables.

This is what turns one flow into a batch job: a list of captions, links, search terms or accounts, and a flow that runs until the rows run out. Because each pass draws different content, no two runs are identical — which matters more than it sounds.

## Conditions

An **If / Else** step branches on something observable: whether an element exists, what a field contains, how a comparison comes out. Steps nest inside either branch.

The most useful condition in practice is existence. Apps show consent dialogs, rate prompts and "you're offline" banners at unpredictable moments; a flow that checks for them and dismisses them keeps running where a linear flow stops.

## Labels and jumps

**Set Label** marks a position in the flow. **Go to Label** jumps there.

Together they give you loops that conditions alone cannot express — retry blocks, skipping ahead when a state is already satisfied, and returning to a known screen after a branch. Labels are named, so a jump reads as intent rather than a line number.

## Sub-flows

A script block groups a run of steps into one collapsed item you can open and edit separately. Long flows become readable, and a block you have already debugged stops being something you scroll past.

## Recording versus building

Recording is the fastest way to get the shape of a task down. It captures what you did, faithfully — including the parts you did by accident.

What recording cannot infer is intent: that a step should repeat until a list is exhausted, that a dialog appears only sometimes, that a value should come from a variable rather than the literal text you typed. Record first, then edit those in.

## Things that make flows survive contact with reality

- **Target elements, not coordinates**, wherever the option exists.
- **Wait for state, not for time.** "Wait until the feed appears" beats "sleep 3 seconds" on both reliability and speed.
- **Handle the interruption you have seen once.** It will happen again, and it costs one condition.
- **Vary what should vary.** Data lists exist so runs differ from each other; a flow that does the identical thing at the identical moment every day is a pattern.
- **Test on one device before running twenty.** Scaling a broken flow just breaks it faster.

## Next

- [Devices and accounts](devices-and-accounts.md) — running the same flow across a fleet
- [Scheduling](scheduling.md) — putting flows on a calendar
- [AI copilot](ai-copilot.md) — describing a goal instead of building it
