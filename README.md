# Stack

A directory for CS2 players looking for teammates. Players list their usual hours, FACEIT level, role, language and Discord handle. The interface is available in English and Russian.

[Two-minute demo](https://drive.google.com/file/d/19ewu_aCA_JNCLKajCm1XeDKgmRE3DZhn/view) · [Project slides](presentation.html) · [Local setup](QUICKSTART.md)

## Try it

From a checkout with Docker Compose installed, run `docker compose up -d --build` and open [localhost](http://localhost/). The directory starts empty on a new database.

1. Choose **Create profile** and enter the profile details, including your usual hours. Use a fictional Discord handle for the demo.
2. Open **Players**. Filter by level, role or language, then open a card to copy the player's Discord handle.
3. Choose **Only my profiles** to edit or delete a profile from the same browser.

Stack uses a browser session for edits. There are no user accounts, invitations or private messages. Players arrange the game on Discord.

## How it works

The [client](script-api.js) sends requests to the same origin that serves the page. [Nginx](nginx.conf) forwards `/api/` to [Express](backend/src/server.js). The [player routes](backend/src/routes/players.js) apply filters and sorting in PostgreSQL.

For example, this lists players between levels 5 and 8, highest level first.

```bash
curl 'http://localhost/api/players?level_min=5&level_max=8&sort=level-desc'
```

| Request | Action |
| --- | --- |
| `GET /api/health` | Check the API |
| `GET /api/players` | List and filter profiles |
| `GET /api/players/:id` | Read a profile |
| `POST /api/players` | Create a profile |
| `PUT /api/players/:id` | Edit a profile |
| `DELETE /api/players/:id` | Delete a profile |
| `DELETE /api/players/session/all` | Remove the current session's profiles |

## Deployment

For a local demo on Ubuntu 24.04, install Git, Docker Engine and the Docker Compose plugin. The [Compose file](docker-compose.yml) runs Nginx, Node.js 20 and PostgreSQL 16. The setup uses development defaults. Keep it on a local machine and use sample profiles.

See the [startup and shutdown commands](QUICKSTART.md) and [manual checks](CHECKLIST.md).

David Danielian · Innopolis University · [MIT license](LICENSE)
