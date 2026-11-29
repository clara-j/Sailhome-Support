# Sailhome

**Your Health data, sailed home to servers you own.**

Sailhome is an iPhone and iPad app that copies the data you choose from Apple Health, and a few other places on
your device, to a server that you run yourself: **VictoriaMetrics**, **InfluxDB** or **PostgreSQL**. From there you
can chart it in Grafana or use it however you like.

This repository holds help and information about the app. To ask a question or report a problem, open an issue
here (see [Getting help](docs/help.md)).

## Why Sailhome

- **Your servers.** Readings go to a server you run, ready for Grafana or anything else you like.
- **Private by design.** No account, no developer server, no analytics. Data goes from your device to your server
  and nowhere else.
- **Stays up to date.** After the first copy of your history, iOS wakes the app in the background to send new
  readings as they arrive.
- **All of your history.** The first sync copies everything you already have, going back years.

## What it can send

Only what you turn on. For example:

- **Apple Health:** sleep, heart rate and HRV, body measurements, activity and workouts, mobility and hearing.
- **Reminders:** counts per list, such as open, overdue and completed. Titles and notes are never read.
- **Calendar:** time measures, such as hours booked, meetings and free time. Event titles, notes, places and people
  are never read.
- **Photos:** counts from your photo library, such as photos and videos added each day. The photos themselves,
  places and people are never read.
- **This device:** device state such as battery level and charging, and battery health (maximum capacity, charge
  cycles) from the daily analytics file you share with the app.

The app shows every kind of data it reads in its Data section, where each can be turned off. See
[What Sailhome sends](docs/data.md).

## What you need

- An iPhone or iPad with iOS 26 or later.
- A server you run. No server yet? You can try the app with readings kept on the device first.

## Help pages

| Page | What it covers |
|---|---|
| [Getting started](docs/getting-started.md) | The set-up guide, step by step |
| [Servers](docs/servers.md) | Connecting VictoriaMetrics, InfluxDB 1.x or 2.x, and PostgreSQL |
| [What Sailhome sends](docs/data.md) | The kinds of data, how they are labelled, and how history is copied |
| [Using the app](docs/using-the-app.md) | Home, statuses, syncing and Settings |
| [Sailhome Pro](docs/sailhome-pro.md) | What is included without a subscription, and what Pro adds |
| [Privacy](docs/privacy.md) | What is read, where it goes and what stays on your device |
| [Troubleshooting](docs/troubleshooting.md) | Common problems and how to fix them |
| [Questions and answers](docs/faq.md) | Short answers to frequent questions |
| [Getting help](docs/help.md) | How to ask a question or report a problem |
| [Grafana dashboards](grafana-dashboards/README.md) | Ready-made dashboards to import, starting with Sleep for PostgreSQL |

## Availability

Sailhome is in testing through TestFlight and is not yet on the App Store.

Website and privacy policy: [sailhome.clara.systems](https://sailhome.clara.systems/)
