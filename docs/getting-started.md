# Getting started

Connect one test iPhone and record a short task. Allow extra time for the first Xcode download and device setup.

## Before you begin

- A Mac running macOS 13.5 or later. Choose the [compatibility test build](https://icemoon.app/install) for Apple silicon or Intel.
- An iPhone running iOS 16 or later and a USB data cable. [Check supported models](https://icemoon.app/devices).
- An Apple ID — free is fine, no paid developer membership needed
- Around 20 GB free (Xcode is large)

## 1. Install

The full step-by-step, with screenshots, lives at **[icemoon.app/install](https://icemoon.app/install)**. In outline:

1. Choose a [compatible Xcode release](https://developer.apple.com/xcode/system-requirements) and complete the initial setup. Include the iOS platform components. Apple also offers [older Xcode releases](https://developer.apple.com/download/all/).
2. Add your Apple ID in **Xcode → Settings → Accounts**.
3. Download the build for your Mac from the Icemoon dashboard, move it to Applications and follow the [installation guide](https://icemoon.app/install#step-3).
4. Open the app. On first launch it installs the rest of what it needs by itself and shows progress while it works.
5. Paste your activation code.

## 2. Prepare the phone

Connect the iPhone over USB, then:

- Tap **Trust** on the phone when asked
- Enable **Settings → Privacy & Security → Developer Mode** and reboot when prompted

Both are one-time, and both are deliberate physical-presence gates — there is no way to script them.

## 3. First connection

In the Icemoon dashboard, select **Add New Device** and follow the prompts. Keep the phone unlocked and connected while the first setup finishes. Check that the dashboard shows the phone’s live screen.

If the phone is missing, [check trust and Developer Mode](https://icemoon.app/install#step-6), then [repeat the connection step](https://icemoon.app/install#step-7).

## 4. Your first flow

1. Open Calculator on the phone and clear the display.
2. Select the phone in Icemoon and press **Record**.
3. Enter **2 + 3 =** on the live screen, then press **Stop** in Icemoon.
4. Clear the display again. Start from the same Calculator screen and press **Run**.

Look for **5** on the iPhone. If the result differs, check the starting screen and the recorded steps. You can also [try this check with Claude](https://icemoon.app/mcp#first-test).

From there, see [Building flows](building-flows.md) for the parts recording cannot capture on its own: conditions, variables, loops and data lists.

## Where things live

| | |
| --- | --- |
| **Devices** | Connected iPhones, live screens, per-device settings |
| **Flow** | The step timeline for the selected device |
| **Toolbox** | Actions you can drag into a flow |
| **Library** | Saved flows you can reuse and schedule |
| **Calendar** | Scheduled runs |
| **Accounts** | Credentials and per-device assignment |

## If something goes wrong

The [FAQ](faq.md) covers the failures people hit most: the "damaged app" message, an untrusted developer prompt, and setup that appears to stall. If none of it fits, [open an issue](https://github.com/icemoon-dev/icemoon/issues/new/choose).
