# Devices and accounts

## The fleet

Every iPhone connected to the Mac over USB appears on the dashboard with its screen mirrored live. You can watch all of them at once or open one full size.

Devices are independent: a flow runs against a device, and several devices can run different flows — or the same flow with different data — at the same time.

### Practical notes on running more than a few

USB power is the first thing that bites. A phone that is charging while it works draws real current, and a hub without the budget for it produces disconnects that look like software faults. Several smaller powered hubs beat one large one, because a misbehaving hub then takes down four devices instead of twenty.

Heat is the second. Devices running all day throttle when they get warm, and a fan across the rack is the cheapest reliability improvement available.

There is a longer write-up on all of this in [How to build an iPhone farm](https://icemoon.app/blog/how-to-build-an-iphone-farm).

## Accounts

The accounts table holds credentials and related fields, organised by platform. Each row is one account.

Assign an account to a device, and flows running on that device resolve account variables to that row's values. The same flow then does the same work as a different account on each phone, without any per-device editing.

Fields are referenced from steps as variables, so a login step reads as "type the login field of this device's account" rather than a literal string.

### One-time codes

Sign-in flows that require a code from email or SMS can retrieve it as part of the flow rather than stopping to wait for a human. The code arrives as a variable like any other value and feeds straight into the next step.

## Proxies

A proxy is assigned per device alongside its account.

The pairing matters more than either setting alone. An account that has always been seen from one network and suddenly appears somewhere else is a louder signal than anything happening on screen — so once an account and an egress are paired, keep them paired.

Worth knowing about iOS specifically: proxy settings belong to the Wi-Fi network, not to the device or the app. Assigning egress per device therefore means either a separate SSID per device, routing decisions made upstream by MAC address, or letting the fleet layer own the assignment so there is one source of truth. The third is what per-device assignment in Icemoon gives you.

## Unlock and preconditions

A flow can require the device to be unlocked before it starts, so a run does not silently tap at a lock screen. Preconditions like this turn a class of confusing partial failures into a clear one.

## Recording actions to a container

Actions executed against a device — whether by you, by a flow, or by the AI copilot — can be captured into an editable container on the device page. It is the quickest way to turn something you just did by hand into a repeatable flow.

## Next

- [Scheduling](scheduling.md) — unattended runs
- [Building flows](building-flows.md) — variables and data lists
