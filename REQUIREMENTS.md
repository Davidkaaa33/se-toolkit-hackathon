# Hackathon project

Stack was built for the Software Engineering Toolkit hackathon at Innopolis University. The first version covered player profiles and search. The second packaged the client, API and database for deployment together.

## Implementation

| Requirement | Where to look |
| --- | --- |
| A player can list their availability and contact details. | [Profile form](index.html) and [client](script-api.js) |
| Players can find teammates by role, level, language and play style. | [Filters and sorting](backend/src/routes/players.js) |
| Players can edit and remove their own profiles. | [Browser sessions](backend/src/middleware/session.js) and [profile routes](backend/src/routes/players.js) |
| Profiles persist between restarts. | [Database setup](backend/src/db/init.js) and [PostgreSQL volume](docker-compose.yml) |
| The site and API share one address. | [Nginx configuration](nginx.conf) |
| The application can run on a clean machine. | [Docker Compose instructions](QUICKSTART.md) |

## Demonstration

The [presentation](presentation.html) covers the problem, implementation and demo. The VM address in the slides belongs to the original university setup. Use the [local demo](README.md#try-it) to try the current code.

The [manual checks](CHECKLIST.md) cover profile creation, filtering, edits and deletion across browser sessions.
