# Database Setup

Log4YM supports two database providers. You can switch between them at any time in **Settings > Database**.

![Database Settings](images/settings-database.png)

---

## Local (LiteDB)

The simplest option — no external services required. Log4YM stores everything in a single file on your computer.

- **Zero configuration** — Just select "Local" and you're done
- **Portable** — The database file lives alongside the application
- **Offline-ready** — No internet connection needed
- **Single machine** — Data stays on the computer where you run Log4YM

Best for operators who use Log4YM on one machine or prefer to keep data local.

---

## Cloud (MongoDB)

Sync your QSOs, settings, and panel layouts across all your devices automatically.

- **Multi-device sync** — Log from your desktop, laptop, or browser — everything stays in sync
- **Free tier available** — MongoDB Atlas M0 cluster is free forever (512 MB)
- **Automatic backup** — Atlas provides automated backups
- **Self-hosted option** — Run your own MongoDB server if you prefer

### Setting Up MongoDB Atlas (Free)

1. Go to [mongodb.com/atlas](https://www.mongodb.com/atlas) and create an account
2. Create a free **M0 Sandbox** cluster (select a region close to you)
3. **Create a database user** — Choose a username and password
4. **Network access** — Add your IP address, or use `0.0.0.0/0` to allow access from anywhere
5. **Get the connection string** — Click **Connect > Drivers** and copy the URI

   It looks like: `mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/`

6. In Log4YM, go to **Settings > Database**
7. Select **Cloud** as the provider
8. Paste your connection string
9. Set the database name (default: `Log4YM`)
10. Click **Test Connection** to verify, then **Save & Reconnect**

### Docker / Self-Hosted MongoDB

If you prefer to run MongoDB locally:

```bash
# Run MongoDB in Docker
docker run -d --name mongodb -p 27017:27017 mongo:7

# Connection string for local MongoDB
mongodb://localhost:27017
```

### Docker Compose

```yaml
environment:
  - MongoDB__ConnectionString=mongodb+srv://user:pass@cluster.mongodb.net/?retryWrites=true&w=majority
  - MongoDB__DatabaseName=Log4YM
```

### From Source (appsettings.json)

```json
{
  "MongoDB": {
    "ConnectionString": "mongodb+srv://user:pass@cluster.mongodb.net/?retryWrites=true&w=majority",
    "DatabaseName": "Log4YM"
  }
}
```

---

## Switching Providers

You can switch between Local and Cloud at any time:

1. Open **Settings > Database**
2. Select the new provider
3. Configure the connection if needed
4. Click **Save & Reconnect**

> **Note:** Switching providers does not migrate data between them. Each provider maintains its own data store.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **Can't connect to Atlas** | Verify your IP is in the Atlas network access list |
| **Authentication failed** | Double-check username and password in the connection string |
| **Timeout connecting** | Check firewall rules — MongoDB Atlas uses port 27017 |
| **Data not syncing** | Ensure all devices use the same connection string and database name |
