# SiteWatcher

[SiteWatcher](https://github.com/NikKurkov/sitewatcher) checks website
availability, response times, TLS certificates and domain expiry. It can publish
status pages and send Telegram alerts.

Run the following commands in this directory:

```sh
docker compose up -d --wait
docker compose exec web sitewatcher setup
```

Open http://127.0.0.1:18080. The setup command creates the first owner account.
Set `SITEWATCHER_PORT` to change the local port. For remote access, see the
[reverse proxy setup](https://github.com/NikKurkov/sitewatcher/blob/main/docs/usage.en.md).

Web and worker share the `sitewatcher-data` volume. Keep it to retain the
monitoring history and settings when replacing containers.
