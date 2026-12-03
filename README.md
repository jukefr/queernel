# Queernel

Discord bot for the Queernel server that verifies 42 school students through the official 42 OAuth2 flow and assigns the verified role automatically.

![Node.js](https://img.shields.io/badge/Node.js-%3E%3D%2016-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Discord.js](https://img.shields.io/badge/Discord.js-v14-5865F2?style=flat-square&logo=discord&logoColor=white)
![42](https://img.shields.io/badge/42-OAuth2-000000?style=flat-square&logo=42&logoColor=white)
[![License](https://img.shields.io/badge/license-AGPL--3.0-blue?style=flat-square)](https://github.com/jukefr/queernel/blob/main/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

## What it does

- Welcomes new Discord members and sends them a 42 OAuth2 verification link via DM.
- Verifies student accounts against the 42 API using CSRF state tokens.
- Assigns the configured 42 role once verification succeeds.
- Exposes a `/health` endpoint for container health checks.

## Quick start

The bot code and full setup guide live in [`bot/`](./bot) (see [`bot/README.md`](./bot/README.md) for Discord Developer Portal, 42 OAuth2, and Docker/Coolify instructions).

Requires Node.js 16 or newer (or Docker).

```bash
git clone https://github.com/jukefr/queernel.git
cd queernel/bot
cp env.example .env
# Fill in Discord and 42 OAuth2 credentials in .env
npm install
npm start
```

Or build and run with Docker:

```bash
npm run docker:build
npm run docker:run
```

## License

AGPL-3.0-or-later. See [LICENSE](./LICENSE).
