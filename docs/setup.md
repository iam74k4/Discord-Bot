# Setup

## Requirements

- Node.js 22.22.0 or higher (`.nvmrc`; `nvm use` picks it up)
- Discord Bot Token
- Discord Application Client ID

## Steps

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Create a `.env` file in the project root (you can copy from `.env.example`):

```bash
cp .env.example .env
```

Required variables:

```env
DISCORD_TOKEN=your_discord_bot_token
DISCORD_CLIENT_ID=your_discord_client_id
```

For **production** (`NODE_ENV=production`), also set at least one bot owner ID (needed for `/owner` and operational control):

```env
BOT_OWNER_IDS=your_discord_user_id
```

See [.env.example](../.env.example) for all configuration options and [docs/deployment.md](deployment.md) for the full environment variable reference.

### 3. Get Discord Credentials

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a new application or select existing one
3. Go to "Bot" section and copy the token
4. **Enable Privileged Intents**: Go to "Bot" > Enable `SERVER MEMBERS INTENT`.
   If you set `VOICEVOX_URL` (text-to-speech), also enable
   `MESSAGE CONTENT INTENT`: the bot then requests it, and Discord refuses the
   login (so the whole bot fails to start) when it is not enabled
5. Go to "OAuth2" > "General" and copy the Client ID
6. Go to "OAuth2" > "URL Generator":
   - Select scopes: `bot`, `applications.commands`
   - Select bot permissions: `View Channels`, `Send Messages`, `Embed Links`,
     `Attach Files` (recordings), `Read Message History` (`/community poll
end`), `Connect` (voice), `Manage Roles` (`/admin role`), and `Speak` if
     you use `/tts`
   - Optional: `Set Voice Channel Status` lets the bot show "🔴 keeping
     audio" on the voice channel it buffers (only when the status is empty),
     and `Manage Channels` lets it clear a status it left behind after a crash
     without rejoining
   - Use the generated URL to invite the bot to your server. On joining, the
     bot posts a short welcome in the server's language explaining what it
     does, how to turn voice auto-join off, and any permission it is missing

## Usage

### Development

Run the bot with hot-reload:

```bash
npm run dev
```

### Production

Build and run:

```bash
npm run build
npm start
```

## Tech Stack

| Category     | Technology                    |
| ------------ | ----------------------------- |
| Language     | TypeScript                    |
| Runtime      | Node.js 22+                   |
| Framework    | discord.js v14                |
| Voice        | @discordjs/voice, prism-media |
| Database     | SQLite (better-sqlite3)       |
| Testing      | Vitest                        |
| Code Quality | ESLint, Prettier              |
| Build Tool   | TypeScript Compiler           |
| Development  | tsx (hot-reload)              |
| Scheduling   | node-cron                     |
| Deployment   | Railway                       |
| CI/CD        | GitHub Actions                |

## Available Scripts

| Script                     | Description                                                                    |
| -------------------------- | ------------------------------------------------------------------------------ |
| `npm run dev`              | Start with hot-reload (development)                                            |
| `npm run build`            | Compile TypeScript to JavaScript                                               |
| `npm start`                | Run compiled JavaScript locally (Railway runs `node dist/index.js` directly)   |
| `npm run lint`             | Check code with ESLint                                                         |
| `npm run lint:fix`         | Fix ESLint errors automatically                                                |
| `npm run format`           | Format code with Prettier                                                      |
| `npm run format:check`     | Check code formatting                                                          |
| `npm run type-check`       | Check TypeScript types (source and tests)                                      |
| `npm test`                 | Run unit tests                                                                 |
| `npm run test:watch`       | Run tests in watch mode                                                        |
| `npm run test:coverage`    | Run tests with coverage report and enforce the coverage floors (what CI runs)  |
| `npm run audit:all`        | Run full + production-scoped `npm audit` (see [`docs/quality.md`](quality.md)) |
| `npm run cleanup-commands` | Remove registered Discord commands                                             |

## Project Structure

Feature-based architecture: each feature lives under `src/features/` and exports a lifecycle module from `index.ts`.

- `src/features/index.ts` is the single registry for feature startup and shutdown.
- `src/features/<feature>/commands/` contains only public slash command definitions.
- `src/features/<feature>/application/` is the internal command/application layer.
- `src/features/<feature>/repositories/` contains feature-specific persistence access.
- Feature runtime code should prefer explicit folders such as `integrations/`, `jobs/`, `recording/`, and `tracking/` over a generic `services/`.
- `src/infrastructure/` contains shared runtime infrastructure such as database bootstrap, backup, health, and metrics.
- `src/shared/` contains cross-feature utilities, shared types, and the shared help catalog.
- `src/app-scripts/` contains TypeScript maintenance scripts, while root `scripts/` contains repo workflow shell scripts.
- Dependency direction (features never import each other; lower layers never import features) is enforced by `src/__tests__/architecture.test.ts`.

See [`docs/architecture.md`](architecture.md) for diagrams, the full directory tree and lifecycle rules.

---

[← Back to README](../README.md)
