# Project guide

## Overview
- `velach_bot_server` is the TypeScript backend for the Velach Telegram bot.
- Stack: NestJS 11, Telegraf 4, PostgreSQL (`pg`), PGTyped, and Mustache.
- Bike photos are stored as Telegram file IDs. Database records track owners,
  active/deleted status, sale status, votes, and chat associations.
- The application runs a Telegram bot and an HTTP listener.

## User features
- `/checkbike`: save a bike photo by replying to the user's own photo message.
- `/bikecheck`: show saved bikes for the sender or author of a replied message.
- Inline queries let users share their saved bike photos.
- `/deleted`: browse deleted bikes and restore them.
- `/onsale`: browse bikes marked for sale.
- `/top`: view rankings; `/mylikes`: browse liked bikes.
- `/setstrava`: associate a Strava profile with the user.
- `/start` and `/help`: greeting and help.
- Inline keyboards support navigation, votes, deletion/restoration, and sale toggles.

## Source map
- `src/main.ts`: load `.env`, create `MainModule`, and start the HTTP listener.
- `src/cli.ts`: Commander entry point for database and maintenance commands.
- `src/cli-commands/`: schema creation/deletion, migrations, test seeding, backups,
  and dump cleanup. Run npm scripts from this `server` directory.
- `src/modules/main/`: compose the Telegram bot module.
- `src/modules/configuration/`: environment access and pool configuration.
- `src/modules/pg-pool/`: NestJS-managed PostgreSQL connection pool.
- `src/modules/entities/`: modules for users, chats, bikechecks, votes,
  migrations, feature analytics, and many-to-many associations.
- Entity folders generally contain an entity class, injectable service, Nest module,
  SQL queries, and generated PGTyped wrappers.
- `src/modules/telegram-bot/`: Telegraf lifecycle and update handling.
- Its `command-router/` and `callback-query-router/` dispatch commands/callbacks.
- Its `commands/` contains feature modules, services, keyboards, and templates.
- Its `middlewares/` handles transactions, user/chat persistence, message-age
  filtering, analytics, and private-chat restrictions.
- Its `templates/` provides cached Mustache loading and rendering.
- `src/common/constants.ts`: command names and callback command IDs.
- `src/common/types/` and `src/common/utils/`: bot context, middleware helpers,
  Telegram context/keyboard utilities, database helpers, and test utilities.
- `src/common/database/`: schema SQL, migrations, CLI/test connections, and seeds.

## Runtime and configuration
- Use the Node.js/npm versions pinned by Volta in `package.json`.
- `npm ci`: install locked dependencies.
- `npm run start:dev`: run Nest with file watching.
- `npm run build`: clear `dist` and compile the application.
- `npm run start:prod:server`: run the compiled server (`dist/main`).
- `npm run start:prod:cli -- <options>`: run the compiled CLI (`dist/cli`).
- `ConfigurationService` reads environment variables; entry points load `.env`.
- Database variables: `VELACH_BOT_DB_HOST`, `VELACH_BOT_DB_PORT`,
  `VELACH_BOT_DB_DATABASE`, `VELACH_BOT_DB_USER`, `VELACH_BOT_DB_PASSWORD`,
  `VELACH_BOT_DB_MIN_POOL_SIZE`, and `VELACH_BOT_DB_MAX_POOL_SIZE`.
- Telegram variables: `VELACH_BOT_TELEGRAM_TOKEN`, optional `VELACH_BOT_PROXY_URL`,
  and `VELACH_BOT_MAX_MESSAGE_AGE` (seconds; default 60).
- HTTP variables: `VELACH_BOT_HOST` (default `127.0.0.1`) and
  `VELACH_BOT_PORT` (default `20000`).
- `TelegramBotService` launches Telegraf during module initialization.

## Database workflow
- Entity services accept a `PoolClient` and map SQL rows into entity objects.
- Telegram DB middleware attaches a transaction connection to `ctx.database`;
  use `getContextConnectionOrFail` inside handlers that need it.
- Keep transaction/connection ownership explicit; release acquired clients.
- Edit entity `queries.sql`, then regenerate adjacent `queries.ts` using
  `npm run pgtyped -- --write`; do not hand-edit generated query wrappers.
- PGTyped uses `pgtyped.config.json`, whose database settings are separate from
  runtime environment configuration and require an accessible schema.
- `npm run create-migration -- <name>` creates
  `src/common/database/migrations/<timestamp>-<name>.sql`.
- `npm run apply-migrations` applies pending migrations and records them.
- `npm run create-tables` loads `src/common/database/create-tables.sql`.
- `npm run drop-tables` drops schema objects.
- `npm run seed-test-db` inserts dedicated test fixtures.
- `npm run backup-db -- <directory> <name>` creates a PostgreSQL dump.
- For schema changes, keep fresh-install SQL, migrations, and typed queries
  consistent with the intended schema.

## Tests and validation
- Jest/ts-jest configuration lives in `package.json`; specs are colocated as
  `src/**/*.spec.ts`, with `src/...` imports mapped into the source directory.
- Tests include real PostgreSQL integration tests and require dedicated data.
- Before running tests, configure a disposable test database: the setup below
  destroys its existing tables and replaces their contents.
- Run these steps in order before executing tests:
  1. `npm run drop-tables`
  2. `npm run create-tables`
  3. `npm run seed-test-db`
  4. `npm test`
- For a focused run after the same setup: `npm test -- <spec-path>`.
- `npm run test:watch` and `npm run test:cov` provide watch and coverage modes.
- Fixtures live in `src/common/database/test-database.ts`; Nest test-module,
  connection, and Telegram mock helpers live in `src/common/utils/test-utils.ts`.
- Database specs commonly start a transaction per test and roll it back afterward.
- `npm run lint` checks ESLint/Prettier rules; `npm run lint-fix` applies fixes.
- `npm run build` validates TypeScript and Nest asset packaging.

## Change conventions
- Follow existing NestJS module/provider and dependency injection patterns.
- Use two-space indentation, single quotes, and trailing commas as configured.
- Prefer existing `src/...` imports and shared Telegram context helpers.
- Register new commands in constants, the command router, and its Nest module;
  register new callback actions in constants and the callback query router.
- Preserve middleware ordering and access/ownership checks when changing handlers.
- User-facing messages live in Mustache templates and often use MarkdownV2;
  preserve Telegram escaping and topic/reply behavior.
- `nest-cli.json` copies Mustache templates, schema creation SQL, and migrations
  into `dist`; update asset configuration for other runtime assets.
- Edit this file if you made any changes that affect its content.
