# Getting started

A set-up guide opens the first time you start Sailhome. It takes a few minutes and asks for each permission only
for the data you chose. You can run it again any time from **Settings › Set-up guide**; nothing is reset.

## 1. Welcome

A short summary of what Sailhome does. Tap **Continue**. **Skip** (first start) or **Close** (when run again) leaves
the guide; you can set things up from Home and Settings instead.

## 2. Where should your data go?

Add the server Sailhome sends to:

- **VictoriaMetrics**, **InfluxDB** or **Postgres**: opens the server form. The connection is tested when you save,
  and the server is added only once the test passes. Passwords and tokens are kept in the iOS Keychain.
  See [Servers](servers.md) for what to enter.
- **Try it on this iPhone first** (or iPad): keeps readings in a file on the device, so you can see the app work
  before you have a server. Nothing leaves the device. Add a real server whenever you like.

You can add more than one server; each one receives the same data.

## 3. What should be sent?

Each kind of data has a switch, with a line saying what is read, for example:

- **Sleep:** sleep stages and nightly totals
- **Heart & recovery:** heart rate, variability, oxygen and breathing
- **Activity:** steps, energy, distance, rings and workouts
- **Reminders:** counts per list, never titles or notes
- **Calendar:** time booked and free, never event details
- **Photos:** photos and videos per day, never the images

Without [Sailhome Pro](sailhome-pro.md), Sleep can be switched on and the others are listed under "With Sailhome
Pro". You can change any of this later on Home under **Data**.

## 4. Access

Shown only when something you chose needs a permission that iOS has not asked about yet. It lists what iOS will
ask next (Apple Health, Reminders, Calendar, Photos). Tap **Continue** and iOS shows its own prompts one at a time.

- **Apple Health:** you choose the exact types on the Health screen. Sailhome only reads; it never adds or changes
  anything in Health.
- **Reminders** and **Calendar:** choose **Allow** (or **Allow Full Access**) so the counts and time measures can be
  read.
- **Photos:** choose **Allow Full Access**. With limited access only some photos would be counted, so nothing is
  sent.

You can change your answers later in the Health app and in iOS Settings.

## 5. You're set up

- **Names on your servers:** your name and the device name. They are stored with every reading, so each person
  sending to the same server should use their own name. Use lowercase letters, digits and underscores; spaces become
  underscores ("Alex B" is sent as `alex_b`). **Start syncing** stays off until both are filled in.
- A summary of your servers and how many kinds of data are on.
- Any problems found, such as a refused permission or Background App Refresh being off, each with a button to fix
  it.

Tap **Start syncing**. Home opens and shows the first sync as it runs.

## The first sync

The first sync copies your history, which can take a while if you have years of data. It continues in the
background later, but for a long first copy turn on **Keep screen on** on Home: syncs then run one after another
with the screen awake until everything is copied (it stops by itself when the battery is low).

Next: [Using the app](using-the-app.md)
