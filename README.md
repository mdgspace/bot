# MDG Slack Bot

The Mobile Development Group Slack bot runs on [Bolt for JavaScript](https://docs.slack.dev/tools/bolt-js/) using Slack's HTTP Events API. The command implementations and persistent memory layout are retained from the previous runtime, but Hubot and `hubot-slack` are not runtime dependencies.

## Requirements

- Node.js 24.19.0 and npm 11.17.0 (`.nvmrc` selects the Node release)
- Redis
- A Slack app in the MDG workspace
- A public HTTPS endpoint which forwards `/slack/events` to the configured `PORT` (default `8080`)

## Slack app configuration

Create the new Slack app in the same workspace as the existing bot so stored Slack user IDs continue to identify the same people.

Configure these bot-token scopes:

- `app_mentions:read`
- `channels:history`
- `channels:read`
- `chat:write`
- `groups:history`
- `groups:read`
- `im:write` (opening DMs for scripts that explicitly send to a user)
- `users:read`

Enable Event Subscriptions and set the Request URL to:

```text
https://<public-host>/slack/events
```

Subscribe to these bot events:

- `app_mention`
- `message.channels`
- `message.groups`
- `user_change`

Install the app to the workspace and copy its bot token and signing secret. Then invite the new bot to every public channel (and any private one) where it must receive events or post messages, including `#general` and any scheduled-message destinations:

```text
/invite @<new-app-bot-name>
```

Installing an app does not automatically join its bot to channels. With the documented `message.channels` and `message.groups` events and `chat:write` scope, channel membership is required for the bot's normal event and posting flow. 
Events arrive over HTTP at `/slack/events` by default. To use Socket Mode instead (no public endpoint needed), enable Socket Mode in the Slack app settings, create an app-level token with the `connections:write` scope, and set `SLACK_APP_TOKEN=xapp-...`; `SLACK_SIGNING_SECRET` is then optional. In Socket Mode, Slack events are acknowledged before they are written to the Redis inbox, so an event whose inbox write fails is not retried.

## Configuration

Copy `.env.example` to `.env` and provide at least:

```dotenv
SLACK_BOT_TOKEN=xoxb-...
SLACK_SIGNING_SECRET=...
REDIS_URL=redis://localhost:6379
BOT_NAME=bot
PORT=8080
BOT_ADMIN_IDS=U0123456789
```

The `redis://localhost:6379` value above is suitable only when Redis is reachable on the bot process's own host. In a container, `localhost` refers to that container; use a Redis hostname reachable from the container instead.

`HUBOT_NAME` and `HUBOT_ALIAS` remain accepted as compatibility fallbacks; new deployments should use `BOT_NAME` and `BOT_ALIAS`. Existing command-specific `HUBOT_*` variables remain unchanged because their script behavior is outside this framework migration.

The Redis URL selection order remains `REDISTOGO_URL`, `REDISCLOUD_URL`, `BOXEN_REDIS_URL`, then `REDIS_URL`. For compatibility with the existing brain, a URL path is treated as the key prefix in Redis database 0. For example, `redis://cache:6379/mdg` reads and writes `mdg:storage`. With no path, the key remains `hubot:storage`.

## Running locally

```shell
nvm install
nvm use
npm ci --omit=optional --legacy-peer-deps
npm run build
npm start
```

`npm start` runs the previously built Bolt entrypoint at `scripts/main.js`. Run the locked install and build above after changing code or dependencies. Startup does not install packages or compile code. The standalone launchers validate the build and start the app:

```shell
./bin/bot
bin\bot.cmd
```

The old `bin/hubot` and `bin/hubot.cmd` paths forward to these Bolt launchers for deployment compatibility. They do not load Hubot.

For watch mode, use `npm run dev`. It connects to the configured Slack and Redis services; there is no shell adapter in Bolt.

Local npm commands and standalone launchers automatically load `.env`; already exported variables take precedence.

## Deployment paths

All existing deployment paths remain supported:

- `start_bot.sh` checks for the prepared build and runs it through `npm start`, which loads `.env`.
- `Procfile` starts a `web` process so the Events API route receives traffic.
- `Dockerfile` builds TypeScript in a separate stage and starts `scripts/main.js` as the unprivileged `node` user.
- `docker-compose.yml` loads production configuration from `.env` and publishes container port `8080` on `127.0.0.1:9998`.
- `dev_docker-compose.yml` additionally starts Redis and sets the bot's Redis hostname.

Example Docker commands:

```shell
docker build . -t mdg-bot:latest
docker run --rm --env-file .env -p 127.0.0.1:9998:8080 mdg-bot:latest
```

The reverse proxy must forward the public `/slack/events` URL to the published port without rewriting the request body. Bolt verifies the Slack signature before acknowledging an event.

The supplied Docker and Compose configuration assumes `PORT=8080` inside the container. If that value is changed, update the container port mapping as well. With the supplied Compose file, the reverse proxy connects to host port `9998`, which forwards to container port `8080`.

Production Compose does not provision Redis. Set `REDIS_URL` (or a higher-precedence provider variable) to a Redis host reachable **from the container**; `localhost` refers to the bot container, not the Docker host. Keep the existing Redis key prefix to preserve memory. Use Redis persistence and a non-evicting policy for the brain and inbox.

Run **one active bot deployment** against a brain. During the Hubot-to-Bolt cutover, stop the old Hubot process before starting Bolt; the old runtime does not participate in the new lease. After cutover, a renewable Redis worker lease prevents two Bolt instances from processing the same brain: a second instance fails startup with a clear error, and graceful shutdown retains the lease until the final brain save completes. One Bolt instance can still process up to eight channels concurrently while preserving order within each channel. Accepted message events are written to a Redis inbox before HTTP acknowledgement. Workers process bounded per-channel batches, coalesce brain snapshots, retain transient failures with backoff, and replay pending work after restart. Directory-only `user_change` events are handled outside the command inbox and are rebuilt from Slack at startup.

After 12 failed processing attempts, an event is removed from the live queue and placed in the bounded `<storage-key>:dead-letter` Redis hash (oldest entries beyond 1,000 are discarded), with ordering timestamps in `<storage-key>:dead-letter-order`. Permanent Slack failures such as `missing_scope`, `is_archived`, `account_inactive`, and `invalid_auth` are logged and dropped immediately. Alert on these errors and inspect the dead-letter data when repairing configuration; replay is an explicit operator decision.

A crash between a script's external side effect and inbox completion can repeat that side effect: inbox processing is at-least-once, not exactly-once. Script callbacks and outbound sends are not transactional with inbox completion. Redis durability depends on its persistence configuration. Monitor inbox backlog and error logs for persistent credential/scope failures.

As in the old middleware, incoming DM and group DM commands are disabled. Commands work in private channels the bot is invited to, but `seen` and word/message stats do not record private-channel activity, because they answer in any channel. Thread replies retain the old adapter's thread context. Text on `file_share` messages now reaches listeners; edited/deleted/hidden messages remain excluded. Outbound text is split into 4,000-character chunks, with ordering per destination; send failures are logged. Legacy external command endpoints are unchanged: the HTTP helper follows redirects and fails after 15 seconds, but unavailable third-party services still require an operator-selected replacement.

`natural` remains pinned to the baseline installed version to preserve tokenizer imports. `node-cron` uses v4, which supports the existing named-weekday schedules. The obsolete quote HTML parsers have been replaced without changing the quote command format.

## Lab keys

There are ten numbered keys: `k0` through `k9`, with `k0` as the master key. Each numbered key has one recorded current holder. Assigning a numbered key to someone else replaces its current holder; for example, after `bot alice has k1` and `bot bob has k1`, `bot who has k1` reports bob. `bot who has keys` lists the current holder of each numbered key and all `kx` holders, with `kx` listed last.

`kx` is the group for keys whose numbers are unknown; it is separate from the ten numbered keys and can have multiple holders. Commands without a key number, such as `bot alice has keys` or `bot i have keys of ravi`, add the member under `kx`, not `k0`. Use `bot who has kx` to inspect that group. Explicit numbered keys outside `k0`–`k9` (for example, `k10` or `k71`) are rejected with an error rather than being treated as `kx`.

A member can say `bot i don't have k1` to leave one numbered key, `bot i don't have kx` to leave `kx`, or `bot i don't have keys` to leave all groups. To correct another holder's record, use `bot alice doesn't have k1`; use `bot alice doesn't have kx`, `bot alice doesn't have unknown keys`, or `bot alice doesn't have keys` for the `kx` group. Any negated form is treated as a removal and never as an assignment: `doesn't has`, `don't have`, `does not have`, `no longer has`, `never has`, `hasn't got`, and `is not holding ... anymore` all work, with straight or curly apostrophes. If a name is followed by a negation the bot does not recognise, it refuses to assign the key and points to the `doesn't have` form instead. `bot i gave k1 to bob` transfers one key; `bot i gave kx to bob` transfers the `kx` record; omitting the key transfers all of the sender's recorded keys. Key commands accept trailing spaces and punctuation such as `?`, `.` and `!`. A key whose last holder is removed disappears from `bot who has keys` instead of lingering as an empty entry, and `bot who has k2` reports that nobody is recorded. To clear every holder of a key at once, use `bot drop k2` (or `bot clear k2` / `bot nobody has k2`).

Existing holder data using the old `unknown` group is migrated to `kx`; previously accepted numbered groups above `k9` are preserved in `key-holders-v2-unsupported-backup` for manual review, not reclassified as `kx`. If an existing registry lists multiple holders for a numbered key, the last recorded holder remains current and all listed holders are preserved in `key-holders-v2-multi-holder-backup` for manual review. Existing multi-holder `kx` records remain intact. The old owner-based `key` brain data is retained for recovery but is not guessed into numbered keys. New holder groups start empty under `key-holders-v2`; assign the actual holders in Slack after deployment. If a member explicitly removes all their keys, their old entries are removed from the active legacy array after a one-time backup under `key-legacy-backup`.

## Persistent environment commands

The former `hubot-env` commands are implemented locally and keep the existing `_private["hubot-env"]` brain data:

- `bot env current [--prefix=PREFIX]`
- `bot env file`
- `bot env load --filename=FILE [--dry-run]`
- `bot env flush all [--dry-run]`

All `env` commands, `show users`, `show storage`, `fake event`, and `die` require a human Slack user ID in the operator-configured, comma-separated `BOT_ADMIN_IDS`. With no IDs configured they are disabled. Chat-editable roles do not grant this access. `die` requests graceful shutdown; the deployment's restart policy still applies.

Set `HUBOT_ENV_BASE_PATH` to a dedicated directory containing only files administrators may load. `env load` rejects paths and symlinks outside it. Administrator IDs, the base directory, and Node startup settings cannot be changed through persisted environment commands; change those in deployment configuration and restart.

Credential-like keys (including keys, URLs, passwords, and auth values) are redacted from environment/storage output. `show users` omits emails, and fresh Slack profiles do not collect emails. Existing brain data is retained. Add project-specific sensitive key fragments to `HUBOT_ENV_HIDDEN_WORDS` for environment output. Authorized diagnostic output still goes to the invoking channel: use it only where the remaining data may be shared.

## Verification

```shell
npm run check
```

The test suite uses fake Slack and Redis clients. It does not connect to a Slack workspace.

CI additionally runs `npm run test:redis` with `TEST_REDIS_URL=redis://127.0.0.1:6379` against a disposable Redis service to verify the actual inbox Lua operations. This opt-in test accepts only loopback hosts and deletes only its own randomly named keys.
