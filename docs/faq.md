# Questions and answers

**Do I need an account?**
No. There is no account and no developer server. Your data goes from your device to your server.

**Which servers are supported?**
VictoriaMetrics, InfluxDB 1.x and 2.x, and PostgreSQL. See [Servers](servers.md).

**Can I send to more than one server?**
Yes. Add as many as you like; each receives the same data.

**Can I try it without a server?**
Yes. Choose "Try it on this iPhone first" in the set-up guide, or "Try it without a server" on Home. Readings are kept
on the device.

**Does Sailhome change anything in Apple Health?**
No. It only reads.

**Does it send my whole history?**
Yes. The first sync copies everything you have for the kinds of data you turned on, then keeps up with new readings.

**Will I get duplicates if a reading is sent twice?**
No. Each server keeps one value per series and timestamp.

**I have an Apple Watch and a sleep ring. Are they combined?**
No. Each source is sent separately with its own label, so you can compare them or choose one.

**Can several people send to the same server?**
Yes. Give each person their own name in the set-up guide or Settings › Labels.

**Does it work on iPad?**
Yes, with iPadOS 26 or later. Health data on iPad is whatever the iPad's Health app has.

**How often does it sync?**
Whenever iOS allows background work, when new sleep data arrives, and every time you open the app. You can also
use the "Sync Now" Shortcuts action in an automation.

**What does Sailhome Pro add?**
Every kind of data beyond Sleep. See [Sailhome Pro](sailhome-pro.md).

**What happens to my data if I delete the app?**
Everything the app stored on your device is removed. Data already on your servers stays there.

**Can it send battery health?**
Yes, from the daily analytics file iOS writes, which you share with the app. See
[Battery health](data.md#battery-health).

**Can it read Screen Time?**
No. iOS doesn't let apps read Screen Time data.
