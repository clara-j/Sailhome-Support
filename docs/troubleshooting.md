# Troubleshooting

**Settings › Diagnostics** shows each recent sync and an activity log of every read and send. It is the best place to
start when something looks wrong.

## A Health metric shows "No data"

iOS never tells apps whether Health access was refused: refused access looks exactly like having no data.

- Check access in the **Health** app › your profile picture › **Privacy** › **Apps** › **Sailhome**, and turn on the
  types you want.
- Some readings need a particular device, such as an Apple Watch, or come from another app.
- If you have just allowed access, pull down on Home to sync.

## "Calendar access needed" or "Reminders access needed"

- Tap the warning and **Continue** to see the iOS prompt.
- If you refused before, iOS won't ask again: the warning says **Open Settings**. Turn on access for Sailhome there
  (choose Full Access for Calendar).
- If the warning stays after you allowed access, quit Sailhome from the app switcher and open it again.

## "Photos access is limited to some photos"

Sailhome counts the whole library, so it needs Full Access. Open iOS Settings › Apps › Sailhome › Photos and
choose **Full Access**. Until then nothing is sent for Photos.

## No background syncs

- Turn on **Background App Refresh** for Sailhome in iOS Settings › General › Background App Refresh.
- Don't force-quit Sailhome from the app switcher.
- Low Power Mode reduces background work.
- iOS decides when apps run in the background, so syncs can be hours apart. Opening the app always syncs.

Settings › Background syncing has a checklist.

## The first copy is slow

Years of history can take a while. Turn on **Keep screen on** on Home and leave the device charging; syncs run one
after another until everything is copied.

## "*Server* rejected the credentials"

The server refused the sign-in, so sending to it is paused. Open the server in Settings › Servers, check the
username, password or token, and save: saving tests the connection and resumes sending.

## "*Server* refused some data"

The server rejected some readings. The server's page shows the reason. Often the database or bucket is shared with
other data, or the token cannot write to it.

## Can't save a server with an http:// address

Unencrypted connections are allowed only to home-network and Tailscale addresses, or to names that point only to
them. Use https or TLS, or the server's private address. See [Servers](servers.md#encrypted-and-unencrypted-connections).

## InfluxDB 2.x: "Bucket was not found"

Create the bucket in InfluxDB first, and give the API token read and write access to it.

## InfluxDB: "already holds other data"

Sailhome only writes to a database or bucket that holds nothing else. Choose a name only Sailhome uses.

## "Subscription Unavailable"

The App Store could not load Sailhome Pro. Check your internet connection and that you are signed in to the App
Store, then try again.

## My data appears under a new name on the server

Your name or device name changed (Settings › Labels). Data from then on goes into new series; earlier data keeps the
old names. Change the names back to continue the old series.

## Still stuck?

See [Getting help](help.md).
