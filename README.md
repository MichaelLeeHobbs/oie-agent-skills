# OIE agent skills

**Agent skills and a starter agent context file for Open Integration Engine (OIE) and Mirth Connect work.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

Mirth channel code runs on Rhino, an ES5-era JavaScript engine inside the JVM, and agents trained on modern
JavaScript get it wrong in ways that pass every Node test and fail on the server. This repo gives an agent
the rules, a review checklist, and a workflow for changing a live server through git.

## What's in it

| Path | What it is |
|---|---|
| [`skills/oie-channel-code-review`](./skills/oie-channel-code-review/SKILL.md) | Review channel and code-template JavaScript before it deploys: the Rhino block-scoping trap, ES6 features Rhino lacks, E4X fields that are empty rather than null, scope-map leaks, unclosed connections, PHI in logs, test coverage. |
| [`skills/oie-plugin-development`](./skills/oie-plugin-development/SKILL.md) | Scaffold and build an OIE or Mirth plugin: Maven layout, `plugin.xml`, server and Administrator classes, connectors, migrations, packaging and signing. Nine reference docs. |
| [`templates/CLAUDE.md`](./templates/CLAUDE.md) | A starter context file for a repository that holds an OIE server's channels as files: Rhino rules, channel design, code templates, tests, types, and the channelvault workflow. |

Both skills are adapted from guides by [@pacmano1](https://github.com/pacmano1); each credits its source.

## Install the skills

As a Claude Code plugin:

```bash
claude plugin marketplace add MichaelLeeHobbs/oie-agent-skills
claude plugin install mlh-oie@oie-agent-skills
```

The skills then run as `/mlh-oie:oie-channel-code-review` and `/mlh-oie:oie-plugin-development`. To take
new commits, run `claude plugin marketplace update oie-agent-skills`, then
`claude plugin update mlh-oie@oie-agent-skills`.

For any other agent (Cursor, Codex, opencode, Gemini CLI and others), use the
[`skills` CLI](https://github.com/vercel-labs/skills), which copies each skill into the right place:

```bash
npx skills add MichaelLeeHobbs/oie-agent-skills
```

Or copy a skill folder into your agent's skills directory by hand. They are prose only, with no scripts.

Check: `/mlh-oie:` offers both skills, or your agent lists them when you ask what skills it has.

## Use the context file template

1. Copy [`templates/CLAUDE.md`](./templates/CLAUDE.md) to the root of your channel repository. For an agent
   that reads `AGENTS.md` instead, save it under that name, and put the line `@AGENTS.md` in `CLAUDE.md`.
2. Replace each line that is wholly in `<angle brackets>` with your own: what the integration does, your
   channel defaults, your deploy flow, links to your docs. Replace `<tree>` with the channelvault tree's
   folder (for example `mirth`) and `<profile>` with your connection profile's name. Leave placeholders
   such as `<channel>` and `<planHash>` inside commands as they are.
3. Delete any section you don't use. It loads on every turn, so a line that doesn't change what the agent
   does costs you on every request.

The template assumes a Node toolchain in the repo for tests and types:

```bash
npm install -D @ubercode/channelvault@next @ubercode/mirth-connect-types typescript@6 jest
npm pkg set scripts.typecheck="tsc -p jsconfig.json --noEmit" scripts.test=jest
```

For the `jsconfig.json`, copy the one in the
[mirth-connect-types README](https://github.com/MichaelLeeHobbs/mirth-connect-types#editor-setup).

## Work on a live server through git: channelvault

[channelvault](https://github.com/MichaelLeeHobbs/channelvault) turns a server's configuration into a
directory tree (channel settings as JSON, every script and code template as its own `.js` file) and back,
so channels are edited in an IDE, reviewed as diffs and deployed from a branch. The loop below marks who
runs each step; the template keeps the agent to its own steps.

1. **Person: connect once.** `npx --no channelvault profile add <profile> --host <host> --port <port> --user <user> --dotenv <absolute path to an env file>`
   saves the connection outside every repository, pins the server's certificate and stores the password.
2. **Person: pull** the server into the repo and commit it: `npx --no channelvault pull mirth --profile <profile>`.
   Credentials found in the configuration become `{{env:NAME}}` placeholders; the values go to the env
   file, which git ignores.
3. **Agent: edit** the `.js` and `.json` files on a branch, and run tests and the type check.
4. **Agent: diff** against the server: `npx --no channelvault diff mirth`. Exit 0 means the tree matches.
5. **Agent: plan** with `npx --no channelvault push mirth --deploy --plan-only`, which shows what would change
   and which channels would redeploy, ending with a `planHash`, and hand the plan to the person.
6. **Person: approve and push.** Either the agent calls channelvault's MCP `push` tool with that plan's
   arguments and hash, or the person runs `npx --no channelvault push mirth --profile <profile> --deploy --expect-plan <planHash>`.
   channelvault backs the server up first, refuses if anything changed since the plan was shown, and
   prints the command that undoes the push.
7. **Agent: verify** with `npx --no channelvault logs errors mirth --since 30m`, then commit the refreshed
   `revision` numbers.

channelvault's full agent guide, with every reason code and who fixes it, is
[docs/agents.md](https://github.com/MichaelLeeHobbs/channelvault/blob/main/docs/agents.md).
`npx --no channelvault init-agents mirth --workspace .` writes `.claude/settings.json` deny rules that keep
an agent out of the secret files, plus its own channelvault section in `AGENTS.md`. Keep one channelvault
section, not both: delete the one it appends, or delete the template's and rerun `init-agents --force`
after each channelvault upgrade.

## Typed Rhino API: mirth-connect-types

[`@ubercode/mirth-connect-types`](https://github.com/MichaelLeeHobbs/mirth-connect-types) types the
engine's server-side JavaScript API (the globals, the `$` map shortcuts, and the Java user API classes),
so a plain JavaScript repo gets autocomplete and `checkJs` type checking with nothing compiled for the
server. Add one line to a root `.d.ts`:

```ts
/// <reference types="@ubercode/mirth-connect-types" />
```

## License

MIT. See [LICENSE](./LICENSE).
