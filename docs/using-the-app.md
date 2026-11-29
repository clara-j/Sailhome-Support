# Using the app

## Home

Home answers "is it working?" at a glance.

- **Status:** the overall state and the last sync, for example "Up to date · Last sync 08:55 · Home server". Tap it
  to see your servers.
- **Warnings:** anything that needs you, such as a permission that is off or a server refusing the sign-in, each
  with a button to fix it.
- **Data:** each kind of data with its state and a line showing its latest value and how far back it goes. Tap one
  to see its metrics, turn it off, or check access.
- **With Sailhome Pro:** the kinds of data that need [Sailhome Pro](sailhome-pro.md), when you don't have it.
- **Sync now:** starts a sync straight away. You can also pull down on Home.
- **Keep screen on:** runs syncs one after another with the screen awake until nothing more can be copied. Useful
  for the first copy of a long history. It stops by itself when everything is copied, or when the battery drops
  below 20 % and isn't charging, or in Low Power Mode.
- **Background syncs:** how many background syncs ran this week.

## Statuses

| Status | Meaning |
|---|---|
| Up to date | Everything has been sent |
| Syncing… | A sync is running now |
| Copying history | The first copy is still going; the line says how far back it has reached |
| Waiting for *server* | The server could not be reached; Sailhome tries again later |
| Waiting for unlock | The device is locked and iOS protects the data until it is unlocked |
| Needs *Health / Reminders / Calendar / Photos* access | A permission is off; tap the warning to fix it |
| Needs attention | Something went wrong that needs you, shown on the server's page |
| Off | This kind of data, or every server, is turned off |
| Needs Sailhome Pro | This kind of data is included with Sailhome Pro |
| Set up a server | No server has been added yet |

## Background syncing

After the first copy, Sailhome keeps your servers up to date in the background. iOS decides when apps run in the
background, so syncs happen when iOS allows: when new sleep data arrives, periodically during the day, and
overnight while charging.

For background syncing to work:

- **Background App Refresh** must be on for Sailhome (iOS Settings › General › Background App Refresh).
- **Don't force-quit the app** from the app switcher; iOS doesn't wake apps that were force-quit until they are
  opened again.
- **Low Power Mode** reduces background work.

**Settings › Background syncing** shows a checklist and how many background syncs ran this week.

You can also start a sync from **Shortcuts**: the "Sync Now" action works in automations, for example when you
connect the charger or at a time of day.

## Settings

| Item | What it does |
|---|---|
| Sailhome Pro | The subscription: subscribe, restore, or manage it |
| Servers | Add, edit, turn off or remove servers |
| Background syncing | The background checklist and recent background syncs |
| Labels | Your name and the device name stored with every reading |
| Privacy | What is read, where it goes, what is stored on the device, and the full privacy policy |
| Set-up guide | Runs the guide again; nothing is reset |
| Diagnostics | Recent syncs, and an activity log of each read and send, for when something looks wrong |
| About | The app's version and build |
