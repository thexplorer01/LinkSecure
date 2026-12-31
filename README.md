# LinkSecure · File sharing application

This is a fork of [GaneshDandekar26/LinkSecure](https://github.com/GaneshDandekar26/LinkSecure). The repository contains a React and TypeScript client and a separate Express API using MongoDB. The source includes file uploads, access links and activity views.

## Find your way around

- [Client routes](client/src/App.tsx) connect the public and signed-in screens.
- [Server entry point](server/server.ts) connects to MongoDB and mounts API routes.
- [Configuration notes](server/CONFIGURATION.md), [API documentation](server/API_DOCUMENTATION.md) and [short link guide](server/SHORTLINK_QUICKSTART.md) cover the backend in detail.

## Local development

Use Node.js, npm and a development MongoDB instance. Both directories have npm lockfiles. Set the server's `MONGO_URI`, `JWT_SECRET` and storage settings locally using the configuration notes. Keep credentials out of Git. Use fictional data and isolated services for testing.

In a terminal at the repository root:

```bash
cd server
npm ci
npm run dev
```

In a second terminal from the same root:

```bash
cd client
npm ci
npm run dev
```

Set `VITE_API_URL` to the development API origin if the client and server use different origins. The server defaults to port 5000. Check the allowed client origin before testing sign-in.

## Verification status

Each directory defines `npm run build`. The client also defines `npm run lint`. Server integration scripts can contact external services and require a configured environment. Local compilation alone cannot verify access controls or delivery of shared files.
