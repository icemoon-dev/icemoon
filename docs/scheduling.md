# Scheduling

Flows you have saved can run without you.

## The library

Saving a flow puts it in the library, where it stops being tied to the device you built it on. A library flow can be opened on any device, scheduled, or handed to the AI copilot as a starting point.

Keep names descriptive. Six months in, `morning-report` is findable and `flow-4-final-v2` is not.

## The calendar

Scheduled runs live on a calendar. A task pairs a saved flow with a device and a time, and repeats:

- **Once** — at a specific date and time
- **Daily**
- **On chosen weekdays**

The device page owns execution: when the time arrives, the scheduled flow runs on the assigned device, whether or not anyone is watching.

## Designing for unattended runs

A flow that works while you watch is not automatically a flow that survives a week alone. What changes:

**Failure has to be survivable.** A step that cannot proceed should end the run cleanly rather than leave the device on an unexpected screen for the next scheduled task to inherit. Start flows from a known state — home screen, app closed — instead of assuming the state the last run left behind.

**Interruptions are certain over a long enough window.** Update prompts, consent dialogs, session expiries. Each one you have seen once is worth a condition.

**Timing should not be a metronome.** A task that fires at exactly the same minute every day, runs for exactly the same duration and performs exactly the same number of actions produces a pattern that is obvious in aggregate no matter how natural the individual gestures are. Vary start times, and let data lists vary the work.

**Check the results, not the run.** "The flow completed" and "the flow did the right thing" are different claims. Where it matters, have the flow report — an HTTP step to your own endpoint at the end costs nothing and turns a silent failure into a message.

## Next

- [Devices and accounts](devices-and-accounts.md) — per-device assignment
- [AI copilot](ai-copilot.md) — ad-hoc tasks without building a flow
