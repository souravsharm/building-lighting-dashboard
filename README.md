# Building lighting dashboard

A Node.js application for browsing buildings and storing LED settings. Express handles HTTP requests, EJS renders the dashboard and Mongoose stores the selected LED number in MongoDB.

## Request flow

- [Server](server.js) serves the building overview at `/buildings` and reads or writes lighting settings at `/led`.
- [Data model](models/Schema.js) defines the LED number and related fields.
- [Views](views/) contain the overview, lighting form and missing-page template.

## Local setup

Install the dependencies with `npm install`. Set the `MONGODB_URI` environment variable to a private development connection string and use a database with an initial LED record, since the read route expects one. Run `node server.js` and open `http://localhost:3000/buildings` unless you set a different port. The dashboard records settings. Physical device control requires a separate integration.
