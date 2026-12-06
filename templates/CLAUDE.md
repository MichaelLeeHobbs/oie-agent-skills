# <project name>

<One or two sentences: what this integration does, which systems it connects, which message types it carries.>

This repository holds the configuration of an Open Integration Engine (OIE) or Mirth Connect server as files. Every channel script, filter, transformer and code template runs in the engine's **Rhino** JavaScript runtime, not Node. The Rhino rules below apply to nearly every change.

## Session start

Run `npm ls --depth=0`. If it exits non-zero (usually after a `package.json` or lockfile change was pulled), run `npm ci` and say so before doing anything else. A stale install makes the type check and the editor report engine APIs as missing.

## Rhino: hard rules for all engine JavaScript

Rhino is ES5 with partial ES6, and how much ES6 depends on `rhino.languageversion` in `mirth.properties`: a fresh install sets `es6`, a server upgraded from an older Mirth may still be on `1.8`, where `for...of` is a syntax error and `Map`/`Set` are undefined. <Say which this server runs.> The type check cannot see these gaps, so they fail or misbehave only on the server:

- **Never use**: template literals (they produce the literal `${…}` text; use `+` or `.join('')`), `async`/`await`, `Promise`, optional chaining `?.`, nullish `??`, `class`/`extends` (use constructor functions and `.prototype`), `import`/`export`/`require`, `for...of` (use `.forEach()` or an indexed loop), spread in parameter lists, default parameters (use the nullish default below), `Object.values`/`entries`/`fromEntries`, `Array.prototype.flat`/`flatMap`, shorthand object properties (write `{ status: status }`). Treat `Map`, `Set` and `Symbol` as unavailable unless you have checked them on this server.
- **Use freely**: `const`, `let`, arrow functions, destructuring, `Object.keys`, `Object.assign`, ES5 array methods, `includes`, `padStart`/`padEnd`.
- **Loop bodies: `let`, never `const`.** Rhino hoists a `const` or `let` declared inside a loop body to one function-scoped binding, so a `const` keeps its first value on every pass. Use `let` there and say why in a comment; use `.forEach()` when a closure inside the loop captures the variable. `const` at function scope is fine.
- **Nullish default without `??`**: read the input once into a local, then `value === null || typeof value === 'undefined' ? fallback : value`. Use `||` only when every falsy value should take the default.
- **Java values are not JS values.** Values from `msg`, the maps and Java calls are often `java.lang.String` or E4X nodes. Coerce with `String(x)` before comparing, `JSON.parse`, or `switch`. A JS number passed where Java expects `Object` becomes a `Double`, so `map.get(1)` misses an `Integer` key: use `java.lang.Integer.valueOf(1)`.
- **E4X fields that are missing are empty, not null.** A missing HL7 segment or field is an empty `XMLList`, so `== null` never fires and `.toString()` returns `''`. Check `.length()` first.
- **Engine globals** need no import: `msg`, `tmp`, `connectorMessage`, `channelMap`, `sourceMap`, `connectorMap`, `globalChannelMap`, `globalMap`, `configurationMap`, `responseMap`, the shortcuts `$c $s $co $gc $g $cfg $r`, `logger`, `router`, `destinationSet`, and Java classes such as `ChannelUtil`, `DatabaseConnectionFactory`, `SerializerFactory`, `AttachmentUtil`, `DateUtil`. `globalChannelMap` cannot store `null`: guard reads with `$gc(key) || {}`.
- **Log with `logger`**, never `java.lang.System.out`. Never log message content, patient identifiers, credentials or tokens, at any level.
- **Close what you open.** A `DatabaseConnectionFactory` connection closes in `finally`. Use parameterized queries, never SQL built from message values.

## Channel design

- **No payloads in maps.** Maps are stored with every message and held in memory. Pass a message or large object as message content (route it to a channel), and keep maps to small identifiers and flags. `globalMap` and `globalChannelMap` live until restart, so anything unbounded there is a leak.
- **Use the engine's own mechanics.** Set the real data type (HL7 v2, JSON, XML) instead of Raw plus a hand parser, and prefer a stock connector or setting over script that reimplements it.
- **Hoist per-message cost.** A regex compile, a `SimpleDateFormat` or a connection opened per message runs at full throughput. `SimpleDateFormat` is not thread-safe.
- **Secrets and per-environment values** go in the configuration map (`$cfg`) or a channelvault `{{env:NAME}}` placeholder, never in a script.
- <Your channel defaults, for example: message storage mode, pruning window, custom metadata columns, and the queue setting for Channel Writer and TCP Sender destinations (`On Failure` is a sound default).>

## Code templates

- A template is a set of global functions. Declare its dependencies and exports for ESLint with `/* global logger $cfg */` and `/* exported myFunction */`.
- To test a template under Node, end it with a guarded export, which Rhino skips:
  ```js
  if (typeof module === 'object') { module.exports = myFunction }
  ```
  That export makes TypeScript treat the file as a module, so the function is no longer global to the type check. Declare it in a `.d.ts`: `declare global { var myFunction: typeof import('./<tree>/codeTemplates/<library>/myFunction.js'); } export {};`.
- A template change redeploys every channel whose library includes it. Keep shared templates small and stable.

## Tests

- Tests run under Jest in Node with the engine globals mocked (`msg`, the map shortcuts, `logger`). Put logic in template functions a test can call; don't bury it inline in a transformer.
- channelvault names a template file after the template's name in the engine (`formatName(value).js` when the name includes the signature), so a rename in the Administrator renames the file. Find templates in tests through a helper that matches the name prefix, not a hard-coded file name.
- Give each test fresh mocks. A bug fix gets a test that fails without the fix. Cover the missing-segment and error branches, which is where the Rhino traps above bite.

## Types

Engine, Java and Rhino globals are typed by [`@ubercode/mirth-connect-types`](https://github.com/MichaelLeeHobbs/mirth-connect-types), loaded by one line in a root `.d.ts`: `/// <reference types="@ubercode/mirth-connect-types" />`. Check with TypeScript 6 (`checkJs` in `jsconfig.json`, `lib` limited to what Rhino provides); TypeScript 7 no longer infers ES5 constructor functions. If an engine API is missing or wrong, fix it in that package, not here. Run `npm run typecheck` (`tsc -p jsconfig.json --noEmit`) before calling a change done.

## The server as files (channelvault)

`<tree>` is a [channelvault](https://github.com/MichaelLeeHobbs/channelvault) tree of the server (run it as `npx --no channelvault`, the pinned devDependency; bare `npx channelvault` can fetch an unrelated package). Code templates are `codeTemplates/<library>/<template>.js`; channel scripts are the `.js` files under `channels/<channel>/`; settings are in `channel.json` and `library.json`. The full agent guide is `node_modules/@ubercode/channelvault/docs/agents.md`.

- **Edit** the `.js` and `.json` files. Leave `id`, `revision`, `channelvault.json` and the `{"@file": …}` / `{"@ref": …}` markers alone. A new channel, library or template needs its own new UUID and name.
- **Secrets.** `{{env:NAME}}` is a placeholder for a value kept outside git. Never replace one with a real value, and never read, print or copy `.env`, `.secrets/`, `~/.channelvault/credentials`, a profile's env file, `~/.channelvault/backups/`, a `.backup/` folder or any folder given to `--backup-dir`.
- **Connection.** A saved profile supplies the server, login and env file. Reads take no connection flags; a write names the profile (`--profile <profile>`). Never pass `--host`, `--port`, `--user`, `--pass`, `--insecure`, `--tls-fingerprint` or `--dotenv`, and never set `MIRTH_*`.
- **On your own** you may run `status`, `diff` (exit 0: the tree matches the server), `push --plan-only`, `channel <action> --plan-only`, `logs`, `profile list` and `profile check`, each with `--json`, or the matching MCP tools when the channelvault MCP server is connected. Log and error text can quote patient data: summarise it (channel, error kind, count), never copy it into files, commits, tickets or chat.
- **Before any push**, show the plan from `push --plan-only` with the exact options the push will use (`--deploy`, or `--deploy-new` when the change adds a channel; `--pause <channel>`): what changes and which channels redeploy. Push only on an explicit yes for that plan: through the MCP `push` tool with the same arguments, its `planHash` and the `profile`; without MCP, give the person `npx --no channelvault push <tree> --profile <profile> <same options> --expect-plan <planHash>` to run at a terminal. `[plan-stale]` means the plan changed: plan again and ask again.
- **A person's, not yours**: a real `push` from the shell, `pull` and `explode` (they replace the tree and drop uncommitted edits), `implode`, `backup`, `restore`, `adopt`, `init-agents`/`init-vscode --force`, `profile add|set|set-password|repin|remove`, `channel pause|resume|stop|start`, and any `--yes`, `--force`, `--allow-deletes`, `--whole-server`, `--overwrite-config-map` or `--no-backup`.
- **Reason codes.** Every error starts with one (`[no-connection]`, `[env-incomplete]`, …). The table in the agent guide says whether you fix it or a person does; for a person's, stop and say so.
- **After a deploy**, check `logs errors <tree> --since 30m` and `logs server <tree> --level WARN`, confirm `diff` exits 0 and a fresh `push --plan-only` shows no changes, then commit the tree files the push refreshed (`revision` numbers, `channelvault.json`).
- <Your flow, for example: deploy the branch before it merges, so `main` always equals what is live; open the PR once the deployed change is confirmed working.>

## Review

Before deploying, review changed channel and template JavaScript with the `oie-channel-code-review` skill from [oie-agent-skills](https://github.com/MichaelLeeHobbs/oie-agent-skills).

## Where things are

<Links to your docs: architecture and message flow, routing, each workflow, the configuration-map keys and what reads them.>
