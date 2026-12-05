# Barcamp 9 · Vote

A React interface for browsing and voting on Barcamp 9 session topics.

> **Status** · Academic project · Discontinued

## Tech Stack

JavaScript, React, Material UI, and React Scripts.

## Getting Started

Start the [Registration API](https://github.com/thanaphatpanmas/barcamp-register-9) first. The local voting client uses `http://localhost:8080/api` for topic and voting requests and links to the registration page at `http://localhost:3000/register`.

To match the voting link in the registration app, set `PORT=4000` in `client-js/.env.local`. From the repository root, run:

```bash
cd client-js
npm ci
npm run dev
```

Open `http://localhost:4000`. Review the [client configuration](client-js/src/services/config.js) for local URL changes and the [environment example](client-js/.env.example) for production settings such as `REACT_APP_API_PREFIX` and `REACT_APP_REGISTER_DOMAIN`.

## Project Structure

- [client-js/](client-js/) — Voting interface.
- [deploy/](deploy/) — Original deployment scripts for the voting client and its companion server.

## Related Repositories

[Barcamp 9 · Registration](https://github.com/thanaphatpanmas/barcamp-register-9) · [Barcamp 9 · Admin](https://github.com/thanaphatpanmas/barcamp-admin-9)
