# Grafana dashboards

Ready-made Grafana dashboards for the data Sailhome sends, one folder per kind of server.

| Server | Dashboard | What it shows |
|---|---|---|
| PostgreSQL | [Sailhome — Sleep](postgresql/sailhome-sleep.json) | Last night, stages through the night, trends, bedtime and wake time, overnight signals such as wrist temperature and HRV, and a side-by-side comparison of two sleep sources |

More dashboards, and versions for VictoriaMetrics and InfluxDB, will follow.

## Sailhome — Sleep (PostgreSQL)

### What you need

- Sailhome sending **Sleep** to a PostgreSQL server (Sleep is included without [Sailhome Pro](../docs/sailhome-pro.md)).
  Most of the overnight signals (wrist temperature, respiratory rate, heart rate and HRV during sleep) need **Heart &
  recovery** turned on as well.
- That PostgreSQL server added to Grafana as a data source.
- Grafana 13 (built and tested on 13.2; older versions may not open it).

### Import it

1. Download [sailhome-sleep.json](postgresql/sailhome-sleep.json).
2. In Grafana: **Dashboards › New › Import**, upload the file, and choose a folder.
3. At the top of the dashboard, choose your PostgreSQL data source under **Server**, then your **Dataset** and
   **User** (the database and name labels from the app; see [What Sailhome sends](../docs/data.md#labels)).

The other choices fill themselves in: **Source** lists the apps and devices that recorded your sleep (Apple Watch
first if you have one), **Night** picks the night for the top rows, and **Compare: A** and **B** choose two sources
to compare.

### Good to know

- The dashboard reads Sailhome's default tables (`sailhome_samples`). If you changed **Table** when adding the server
  in the app, replace `sailhome_samples` in the JSON with your name before importing.
- Nights are stamped at 12:00 UTC on the morning they ended, so the dashboard runs in UTC. Bedtime and wake time are
  shown in each night's own time zone.
- Sources are never added together. If your Watch and another app both record a night, each is shown separately.
- Nights appear after the first sync has copied your sleep history, which can take a while for years of data.

Found a problem or have an idea for a dashboard? Open an issue (see [Getting help](../docs/help.md)).
