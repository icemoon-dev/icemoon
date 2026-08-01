# Getting started

From download to your first working flow. Budget about fifteen minutes, most of it waiting on downloads.

## Before you begin

- A Mac with Apple Silicon (M1 or newer)
- An iPhone and a USB cable
- An Apple ID — free is fine, no paid developer membership needed
- Around 20 GB free (Xcode is large)

## 1. Install

The full step-by-step, with screenshots, lives at **[icemoon.app/install](https://icemoon.app/install)**. In outline:

1. Install **Xcode** from the Mac App Store and open it once so it downloads the iOS platform package. This is required even though its name only mentions the Simulator — without it nothing can be installed on a real iPhone.
2. Add your Apple ID in **Xcode → Settings → Accounts**.
3. Download Icemoon from your dashboard, move it to Applications, and clear the download quarantine:
   ```
   xattr -cr /Applications/AutomationStudio.app
   ```
4. Open the app. On first launch it installs the rest of what it needs by itself and shows progress while it works.
5. Paste your activation code.

## 2. Prepare the phone

Connect the iPhone over USB, then:

- Tap **Trust** on the phone when asked
- Enable **Settings → Privacy & Security → Developer Mode** and reboot when prompted

Both are one-time, and both are deliberate physical-presence gates — there is no way to script them.

## 3. First connection

Back in Icemoon, the iPhone appears in the device list. The first time you connect a device, the app builds and installs its automation runner onto the phone. That build takes a few minutes; afterwards connecting is close to instant.

The device is now live on the dashboard with its screen mirrored.

## 4. Your first flow

The fastest way to learn the tool is to record something rather than build it.

1. Open the device and press **Record**.
2. Perform a small task on the live screen — open an app, tap through two screens, type something.
3. Press **Stop**.

Every action you performed is now a step in an editable flow. Open any step to adjust it, delete the ones you did not mean, and press **Run** to watch it replay.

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
