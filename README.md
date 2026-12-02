# BlueWatch

BlueWatch is a small REST API built with Node.js, Express, and PostgreSQL. It provides endpoints for retrieving missions and reports, and for creating or updating volunteers.

## Requirements

- Node.js 18 or newer
- npm
- PostgreSQL

## Getting started

1. Clone the repository and install dependencies:

   ```sh
   git clone https://github.com/diiego-s/BlueWatch.git
   cd BlueWatch
   npm install
   ```

2. Configure the PostgreSQL connection in [`db.js`](./db.js) for your local database. The application expects a database named `BlueWatch` and the tables described below. Keep credentials private and do not commit them.

3. Start the server:

   ```sh
   npm start
   ```

   The API listens on `http://localhost:3000`. For development with automatic restarts, run `npm run dev`.

## Database

The database schema and migrations are not included. Create the tables in PostgreSQL before using the API. The queries expect:

- `missions`: an `id` column
- `volunteers`: `id`, `name`, and `surname` columns
- `reports`: `id`, `type`, `description`, `volunteerid`, and `missionid` columns

Report creation checks that the referenced volunteer and mission exist.

## API

All endpoints return JSON.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/hello` | Health-check style greeting |
| `GET` | `/missions/list` | List missions |
| `GET` | `/missions/:id` | Get a mission by ID |
| `GET` | `/volunteers/:id` | Get a volunteer by ID |
| `POST` | `/volunteers` | Create a volunteer |
| `PUT` | `/volunteers/:id` | Update a volunteer's name |
| `GET` | `/reports/:id` | Get a report by ID |
| `POST` | `/reports` | Create a report |

### Example requests

Create a volunteer:

```sh
curl -X POST http://localhost:3000/volunteers \
  -H 'Content-Type: application/json' \
  -d '{"id":1,"name":"Alex","surname":"Rivera"}'
```

Update a volunteer:

```sh
curl -X PUT http://localhost:3000/volunteers/1 \
  -H 'Content-Type: application/json' \
  -d '{"name":"Alex","surname":"Rivera"}'
```

Create a report:

```sh
curl -X POST http://localhost:3000/reports \
  -H 'Content-Type: application/json' \
  -d '{"id":1,"type":"sighting","description":"Example report","volunteerid":1,"missionid":1}'
```

The API currently has no automated test suite configured.
