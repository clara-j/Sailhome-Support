# Servers

Sailhome sends to servers you run. Add them in the set-up guide or under **Settings › Servers**. You can add any
number, including several of the same kind; each receives the same data.

When you save a server, Sailhome tests the connection, including writing one small test reading named
`sailhome_connection`. The server is added only if the test passes, and it then copies your history from the start.
Passwords and tokens are kept in the iOS Keychain on your device.

## VictoriaMetrics

| Field | What to enter |
|---|---|
| Address | The server's address with its port, for example `https://metrics.home.example:8428` |
| Database | A name stored with every reading as the `db` label, so data from different setups can be told apart. Default: Sailhome |
| Sign-in | None, a token, or a username and password, matching how your server is set up |

VictoriaMetrics keeps one value per series and timestamp, so sending the same reading again never creates a
duplicate.

## InfluxDB

Choose the **Version** first.

### InfluxDB 1.x

| Field | What to enter |
|---|---|
| Address | For example `https://influx.home.example:8086` |
| Database | A database only Sailhome writes to. Default: Sailhome |
| Sign-in | None, or a username and password |

Sailhome creates the database if it does not exist. To protect your other data, it refuses a database that already
holds anything that isn't Sailhome's.

### InfluxDB 2.x

| Field | What to enter |
|---|---|
| Address | For example `https://influx.home.example:8086` |
| Bucket | A bucket only Sailhome writes to. Default: Sailhome |
| API token | A token with read and write access to that bucket |

Create the bucket in InfluxDB first; Sailhome does not create buckets on 2.x. As with 1.x, a bucket that already
holds other data is refused.

## PostgreSQL

| Field | What to enter |
|---|---|
| Host and port | The server's address, port 5432 by default |
| Database | The database to use. Default: sailhome |
| TLS | require (the default), verifyFull (also checks the server's certificate), or disable |
| User and password | A login with permission to create tables in that database, or to write to tables you created for it |
| Table | The base name of Sailhome's tables. Default: sailhome_samples |
| Dataset | A name stored with every row, like the database label on the other servers. Default: Sailhome |

Sailhome creates its tables if they do not exist: series, points and daily summaries, plus views that make
querying easy. If you prefer to create them yourself and give Sailhome a login with limited permissions, the login
needs to read, insert and update those tables.

## Encrypted and unencrypted connections

New servers use encrypted connections (https, and TLS for PostgreSQL). An unencrypted connection (plain `http://`,
or PostgreSQL with TLS off) is allowed only to addresses on your home network or a private VPN such as Tailscale:

- private addresses such as 192.168.x.x, 10.x.x.x and 172.16–31.x.x;
- Tailscale addresses (100.64.0.0 to 100.127.255.255);
- `localhost` and names ending in `.local`;
- other names, such as `fileserver.home`, as long as every address they point to is one of the above. This is
  checked when you save the server.

The server form shows **Not encrypted** for such a connection. If your server is reachable from the internet, use
https or TLS.

## Editing and removing a server

- **Edit** a server from Settings › Servers. Saving tests the connection again.
- **Send to this server** (on the server's page) pauses sending when turned off; it continues where it stopped
  when turned back on.
- **Remove server** deletes its settings, password and any unsent readings from your device. Data already on the
  server stays there; delete it on the server if you want it gone.

## Charting in Grafana

Each metric screen in the app (Home › a data group › a metric) shows the names it uses on your servers under **On
your servers**. Touch and hold a name to copy it into a Grafana query.

Ready-made dashboards are in [Grafana dashboards](../grafana-dashboards/README.md), starting with Sleep for
PostgreSQL.
