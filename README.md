# SnapScrapper Server

Small Express API behind [SnapScrapper](https://github.com/fabwaseem/snapscrapper). Given a Snapchat username it reads the public profile page, returns the profile details and the public story videos it finds, and can stream a single video or a ZIP of several.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/scrape` | Body `{ "username": "..." }`. Fetches `snapchat.com/add/<username>` and returns username, title, bio, profile picture and videos |
| `GET` | `/download?url=...` | Streams one video as MP4 |
| `POST` | `/download-all` | Body `{ "videos": [...] }`. Returns the videos as a ZIP (built with `archiver`) |

## Run

```bash
npm install
npm run dev          # nodemon
npm run build && npm start
```

`PORT` sets the port (default 5000). A `Procfile` is included for Heroku-style hosts.

## Notice

This reads publicly visible pages only, and it depends on Snapchat's page markup, so it can stop working at any time. Respect Snapchat's terms of service and the rights of the people whose content you download.

## License

MIT, see [LICENSE](LICENSE).

Built by [Waseem Anjum](https://fabwaseem.com).
