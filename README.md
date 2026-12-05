# H.A.L. plugin

H.A.L. is a local-first strength-training app for iPhone. This repository packages its MCP
server as an agent plugin: the manifests and the skill are public, the server stays private.

Installing it lets an assistant read the athlete's training program, workouts, records and
weekly volume, and propose program changes that the athlete approves in the H.A.L. app. The
assistant never writes directly and never invents a load — every number comes from the
on-device training engine.

- Endpoint: `https://mcp.hal.fitness/mcp` (Streamable HTTP)
- App: [hal.fitness](https://hal.fitness)
- Portable manifests: [`plugin.json`](plugin.json), [`mcp.json`](mcp.json)
- Claude's own manifests: [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json),
  [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json), [`.mcp.json`](.mcp.json)
- Skill: [`skills/hal-training/SKILL.md`](skills/hal-training/SKILL.md)

The server itself is not in this repository. Nothing here is executable; a host reads JSON files
and one Markdown skill.

The skill tells an assistant to answer "why does H.A.L. train this way" by quoting the app's own
science library through `get_science_articles`, which lists every article with its summary and
evidence grade and reads one in full by id. It also tells the assistant how to read the body series
and propose a reading, but never to write one directly.

## Install

### Rakazo

Rakazo reads a public GitHub repository directly; there is no package to publish:

```
https://github.com/p3LZ3r/hal-plugin
```

That URL is also what the marketplace submission form takes. Listing it is a separate decision
and has not been done.

### Claude

Claude Code reads a different manifest location (`.claude-plugin/plugin.json`), and this
repository ships it alongside the portable pair, so the skill and the server install together:

```
/plugin install hal-plugin --marketplace p3LZ3r/hal-plugin
```

Server only, without the skill:

```sh
claude mcp add --transport http hal https://mcp.hal.fitness/mcp
```

For claude.ai and Claude Desktop, add a custom connector at
**Customize → Connectors → Add custom connector** with the URL above, then choose Sign in.

### ChatGPT

Add a custom MCP server under **Settings → Plugins → Add custom MCP server** with the URL
above, then choose OAuth. Publishing it in the plugin directory needs a submission and a domain
verification token — see [Publishing](#publishing).

### Grok

```sh
grok plugin install p3LZ3r/hal-plugin --trust
```

That brings the skill and the server from `.mcp.json`. If the server does not appear after a
reload, add it once under `/mcps` with the URL above; the OAuth sign-in is the same.

## Authentication

Authentication is OAuth 2.1, discovered from the server. There is no key to paste and no client
id to configure:

- the user clicks **Sign in** and authorises in the browser, on the H.A.L. consent page;
- dynamic client registration is supported at `/oauth/register`, and client-id metadata documents
  (CIMD) are too, so a host needs no pre-registered client;
- scopes are `hal:read` (always granted) and `hal:write` (optional, for proposals);
- tokens are bound to `https://mcp.hal.fitness/mcp`.

No headers and no secrets belong in `mcp.json`, and none are present.

## Spec versions

The manifests target **Agent Plugins 1.0.0**, the published release:

- `plugin.json` → `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`
- `mcp.json` → `https://agent-plugins.org/schemas/1.0.0/mcp.schema.json`

Rakazo's documentation points at `1.1.0` for both URLs. Both return HTTP 404: 1.1.0 is a working
draft and its schema files are not published, while 1.0.0 is the current release. Both manifests
therefore cite 1.0.0, which the specification requires to match between the two files. When 1.1.0
ships, bumping the two `$schema` strings is the whole change.

Claude Code is the one host that does not read the portable layout: it looks for
`.claude-plugin/plugin.json` and `.mcp.json`. Those three files repeat the same name, version and
server URL and exist only for it, so a change to the server URL or the version has to be made in
both pairs. Every other host reads the root pair.

Name and description sizes follow the stricter of the two specs: the name is 1–64 characters
and the skill description is at most 1024, which also satisfies Rakazo's 80/2000.

## Publishing

Not done here, and none of it is needed to install:

- **Claude directory** — submit through the connector directory; the server must pass review
  with a test account.
- **OpenAI** — upload the plugin, complete domain verification by serving the portal's token as
  plain text at `https://mcp.hal.fitness/.well-known/openai-apps-challenge`, then submit for
  review. The Worker does not serve that path yet.
- **Grok** — the repository URL is the whole installation.
