# FAQ and troubleshooting

## Setup

### macOS says the app is "damaged and can't be opened"

Confirm that you downloaded the correct build from your Icemoon dashboard. If a fresh download still fails, contact support with the exact message and your macOS version.

### Do I really need Xcode, and the iOS "Simulator" component?

Install full Xcode and the components it requests for iOS device support. Icemoon uses your physical iPhone. You do not need every Simulator runtime. See the [installation guide](https://icemoon.app/install#step-1).

### Do I need a paid Apple Developer account?

A free Apple ID works. [Sign in to Xcode](https://icemoon.app/install#step-2) on your Mac before you connect the iPhone.

### The phone says "Untrusted Developer"

On the phone: **Settings → General → VPN & Device Management**, tap the entry with your Apple ID, tap **Trust**. Then reconnect the device.

### First-launch setup seems stuck

It downloads several tools and can take a while on a slow connection. Make sure you are online and that any macOS password prompts have been answered, then quit and reopen — setup resumes where it stopped.

### Does it run on Intel Macs?

The [installation guide](https://icemoon.app/install) lists separate compatibility test builds for Intel and Apple silicon on macOS 13.5 or later. The optional npm launcher for MCP currently targets Apple silicon.

## Devices

### How many iPhones can I connect?

Solo supports one iPhone, Farm up to five, Pro up to ten and Scale up to twenty. See the [plan comparison](https://icemoon.app/#pricing).

### Which iPhone models work?

Icemoon requires iOS 16 or later. Check [your iPhone model](https://icemoon.app/devices), Xcode compatibility and the minimum iOS version for each app you want to use.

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

In the Icemoon dashboard, select **Install MCP**. If your version shows **AI Copilot**, open it and choose **Install to Claude Desktop**. Restart Claude Desktop. For other MCP clients, see the [connection guide](https://github.com/icemoon-dev/icemoon-mcp).

### Which plans include it?

Solo, Farm, Pro and Scale all include the AI copilot and MCP server. [Compare plans](https://icemoon.app/#pricing).

## Privacy and data

### Where does my data go?

Icemoon runs on your Mac and connects to your iPhones over USB.

If you use the AI copilot, screen content can reach the MCP client you connect. Review the [privacy policy](https://icemoon.app/privacy) and the policies of any services you use.

## Billing

### How do I pay?

Choose monthly or yearly billing. Card subscriptions renew automatically until you cancel in the dashboard. Crypto payments in USDT (TRC-20) or SOL cover one billing period. You renew them manually.

### Is there a trial?

There is currently no free trial. Check the [pricing page](https://icemoon.app/#pricing) for the latest plans.

---

Not covered here? [Open an issue](https://github.com/icemoon-dev/icemoon/issues/new/choose) or email hello@icemoon.app.
