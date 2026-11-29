# What Sailhome sends

Sailhome sends only the kinds of data you turn on. The app's **Data** section on Home lists every kind it can read,
with the metrics in each; that list is always the complete and current one.

## Kinds of data

| Group | Examples |
|---|---|
| Sleep | Sleep stages through the night, and nightly totals such as time asleep, time in each stage and awakenings |
| Heart & recovery | Heart rate, resting heart rate, heart rate variability, blood oxygen, respiratory rate, sleeping wrist temperature |
| Body | Weight, body fat, blood pressure, body temperature |
| Activity | Steps, active energy, distance, activity rings, workouts, time in daylight |
| Mobility | Walking speed, step length, walking steadiness, stair speed |
| Hearing | Headphone and surrounding sound levels, loud-environment events |
| Reminders | Counts per list, such as open, overdue, created and completed |
| Calendar | Time measures per calendar, such as hours booked, meetings, free time and invitations waiting |
| Photos | Counts from your photo library, such as photos, screenshots and videos added each day, minutes of video, favourites and deletions |
| Device | Battery level and charging state, battery health such as maximum capacity and charge cycles (for this device and a paired Apple Watch), and how each sync went |

What is available depends on your devices: for example, some readings come only from an Apple Watch.

Photos needs **Full Access** to your library; with access limited to some photos, nothing is sent, since the counts
would be wrong. Photos added each day are sent back to your first photo, but deletions can only be counted from
when Photos is turned on.

## Battery health

iOS doesn't let apps read battery health, but your iPhone or iPad writes it into a daily analytics file. To send it:

1. In iOS Settings › Privacy & Security › Analytics & Improvements, turn on **Share iPhone Analytics** (this also
   shares analytics with Apple). The first file appears the next day.
2. Open **Analytics Data** on the same screen, tap **Select** and choose the "Analytics-" files of the days you want.
   Each day has several; only the large ones from this device and your Apple Watch have battery values, and the
   others are skipped.
3. Tap **Share** and choose **Sailhome** (under More the first time). It reads every file and keeps only the battery
   values. If Sailhome isn't listed, save the files to Files and use **Import battery report** on the Battery health
   page.

Each file covers one day, and a file already imported is skipped. Apple Watch readings are kept apart from this
device's, and each battery is labelled separately, so a replaced device starts its own series. The Battery health
page can remind you when the last report is getting old.

## What is never read

- Reminder titles, notes and locations.
- Calendar event titles, notes, places and attendees. You can choose which calendars are measured; subscribed and
  birthday calendars start off.
- The photos and videos themselves, their locations, the people in them and your albums.
- Anything from Health that you did not allow on the Health screen.

## Labels

Every reading carries labels that say where it came from:

- **user:** your name, set in the set-up guide or under Settings › Labels.
- **device:** the device name, set the same way.
- **source:** the app or device that recorded the reading in Health, such as Apple Watch or another app.
- **model:** the hardware model that recorded it, where Health knows it.

Sources are kept apart: if your Watch and a ring both record sleep, both are sent, each with its own source label.

**Changing your name or device name later starts new series** on your servers. Data already sent keeps the old
names.

## History and new readings

- The first sync copies all of your history for the kinds you turned on, newest first.
- After that, only new readings are sent. iOS wakes the app in the background to do this; see
  [Using the app](using-the-app.md).
- Readings are sent as they were recorded and never changed afterwards. Daily and nightly totals are sent only once
  the day or night is over.
- Turning a kind of data off stops new readings; what was sent stays on your servers. Turning it back on continues
  where it stopped.
- Sending the same reading again never creates a duplicate: each server keeps one value per series and timestamp.
