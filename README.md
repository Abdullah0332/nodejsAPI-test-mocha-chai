# nodejsAPI-test-mocha-chai

A task list REST API built with Express, with API tests written in Mocha and Chai. Tasks are stored in a JSON file through lowdb.

## API

| Method | Path | Action |
| --- | --- | --- |
| GET | `/tasks` | List all tasks |
| GET | `/tasks/:id` | Get one task |
| POST | `/tasks` | Add a task, body `{ "task": "text" }` |
| PUT | `/tasks/:id` | Update the text of a task |
| DELETE | `/tasks/:id` | Delete a task |

## Built with

Express, lowdb, Mocha, Chai, chai-http, nodemon

## Project structure

```
server.js       API routes and server
file.json       Task data
test/index.js   One test for each route
```

## Getting started

```
npm install
npm run dev
```

The server runs on `http://localhost:3000`. `npm start` uses the Windows `SET` command. On macOS or Linux use `npm run dev` or `node server.js`.

Run the tests with:

```
npm test
```

The tests read and change `file.json`, and expect at least two tasks in it.

## Environment variables

| Name | Purpose |
| --- | --- |
| `PORT` | Server port, optional, defaults to 3000 |

## Status and limitations

Learning project from 2021. It uses older library versions.

The lookups in `GET /tasks/:id` and `PUT /tasks/:id` assign the id instead of comparing it, so they act on the first task in the list, whichever id is requested.
