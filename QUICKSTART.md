# Run Stack locally

Install Git, Docker and Docker Compose v2. The default configuration uses ports 80, 3001 and 5432.

```bash
git clone https://github.com/Davidkaaa33/se-toolkit-hackathon.git
cd se-toolkit-hackathon
docker compose up -d --build
docker compose ps
```

Open [the directory](http://localhost/) after the API starts. The backend [initializes the database](backend/src/server.js) on startup. The [seed list](backend/src/db/seed.js) is empty, so create a sample profile to try the filters.

## Check the connection

```bash
curl -fsS http://localhost/api/health
curl -fsS http://localhost/api/players
```

A response of `[]` means the directory has no profiles. If either request fails, check `docker compose logs backend db`. For a page that loads without data, check `docker compose logs frontend` too.

## Stop the demo

```bash
docker compose down
```

PostgreSQL keeps the data in the `postgres_data` volume. Use `docker compose up -d` to start the same installation again.

[Manual checks](CHECKLIST.md) · [API routes](README.md#how-it-works)
