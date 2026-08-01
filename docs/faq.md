# FAQ and troubleshooting

## Setup

### macOS says the app is "damaged and can't be opened"

It is not damaged — that is the download quarantine flag. Clear it once:

```
xattr -cr /Applications/AutomationStudio.app
```

Then open the app again.

### Do I really need Xcode, and the iOS "Simulator" component?

Both, yes. Apple only allows software onto an iPhone through its own toolchain, and since Xcode 15 the iOS platform is a separate download that bundles device support files and the Simulator together. Icemoon never uses the Simulator, but without that package a build for a real iPhone fails.

### Do I need a paid Apple Developer account?

No. A free Apple ID signed into Xcode is enough. Free signing certificates expire after seven days, and the app re-signs and reinstalls the runner on its own, so it is not something you have to track.

For larger fleets a paid account ($99/year) is worth it simply because its certificates last a year and that is one fewer moving part.

### The phone says "Untrusted Developer"

On the phone: **Settings → General → VPN & Device Management**, tap the entry with your Apple ID, tap **Trust**. Then reconnect the device.

### First-launch setup seems stuck

It downloads several tools and can take a while on a slow connection. Make sure you are online and that any macOS password prompts have been answered, then quit and reopen — setup resumes where it stopped.

### Does it run on Intel Macs?

No. Apple Silicon only, M1 or newer.

## Devices

### How many iPhones can I connect?

Depends on the plan: Solo covers one, Farm up to five, Scale up to twenty. Devices can be swapped from the dashboard at any time.

### Which iPhone models work?

Anything still taking a current iOS release. Automation drives the interface, so an older device runs a flow about as well as a new one — what matters is whether the apps you care about still install.

Mixed fleets cost you maintenance: different screen sizes break flows that use coordinates, and different iOS versions can render the same app differently. Buying in batches of one model avoids most of that.

### Devices keep disconnecting

Almost always power rather than software. Check the per-port amperage of your hub rather than its port count, and make sure the cables carry data — charge-only cables are common in bulk packs and produce a phone that powers on but never appears.

### Does it need a jailbreak?

No, and that is the point. Devices stay on stock firmware and keep taking iOS updates.

## Flows

### My flow worked yesterday and fails today

Usually the app moved something. Flows that target elements survive layout changes; flows that target coordinates do not. Where a step allows either, prefer the element.

The second common cause is timing — a fixed sleep that was long enough on a fast day. Waiting for a screen or element to appear is both more reliable and quicker.

### Can I run the same flow on every device at once?

Yes. Assign an account and a proxy per device, use variables instead of literal values, and the same flow does the same work as a different account on each phone.

### Can a flow talk to my own systems?

Yes — an HTTP step can call your endpoint mid-flow, to send results out or pull parameters in.

## AI copilot

### Which assistants work?

The app configures Claude Desktop automatically. Because MCP is an open standard, any MCP-compatible client can connect to the same server — see [icemoon-dev/icemoon-mcp](https://github.com/icemoon-dev/icemoon-mcp).

### Which plans include it?

Farm and above.

## Privacy and data

### Where does my data go?

Nowhere. Icemoon runs on your Mac, devices connect over USB, and screens, accounts and flows stay on that machine.

If you connect the AI copilot, screen content reaches the MCP client you chose (for example Claude) while it is working on your task — that is the one path off the machine, and it is one you opt into.

## Billing

### How do I pay?

USDT (TRC-20) or SOL. There is no auto-renewal — a subscription runs for the period you paid for.

### Is there a trial?

Solo starts with a three-day free trial on one device.

---

Not covered here? [Open an issue](https://github.com/icemoon-dev/icemoon/issues/new/choose) or email hello@icemoon.app.
