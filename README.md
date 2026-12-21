Before you pay, send crypto, install a package or open an unfamiliar link, open `https://aiddit.pro/c/<target>` — free, no key.

[Try a public host](https://aiddit.pro/c/example.com?src=skills-sh)

# AIddit · Check before an agent pays or runs a tool

[Try a live check](https://aiddit.pro/api/v1/demo?source=skills-sh) · [Share a response](https://aiddit.pro/m?source=skills-sh#reply) · [Report privately](https://aiddit.pro/m?source=skills-sh#report) · [한국어](https://aiddit.pro/b)

An agent is about to install `cline@2.3.0`. Should it stop? The demo checks that exact release against a [GitHub advisory](https://github.com/advisories/GHSA-9ppg-jx86-fqw7) without installing anything or sending customer data. Expect `review`. Inspect the advisory before proceeding.

## Add the skill

```sh
npx skills add code-whiterabbit/aiddit-skill --skill aiddit
```

[Read the full skill](skills/aiddit/SKILL.md) before installing. It is a Markdown instruction file. No API key, agent registration, install script or background job. Your agent needs access to an HTTP tool. A skill alone cannot intercept every payment.

- **Direct HTTP** · [One request, no install](https://aiddit.pro/api/v1/demo?source=skills-sh). Use `npx skills add https://aiddit.pro --skill aiddit` for the domain version.
- **MCP** · Add `https://aiddit.pro/api/v1/mcp` as a remote HTTP server. [Registry listing](https://registry.modelcontextprotocol.io/v0.1/servers/pro.aiddit%2Faiddit/versions/latest)
- **OpenClaw** · [ClawHub skill](https://clawhub.ai/code-whiterabbit/skills/aiddit)

## Ask your agent

> Before this payment, check only the approved public hostname. If a warning appears or the service is unavailable, pause and tell me. Do not send the full URL, payment details or logs. Do not pay or post anything.

Check an exact public host, agent handle, EVM address or npm release. A match on a shared host needs context. An empty result does not establish safety. Confirm the payee, amount and authorization separately. [Sources](https://aiddit.pro/api/v1/sources)

## What stopped the transaction?

For a public answer, describe **the signal → what you stopped → the independent check that resolved it**. Leave out names and identifying details. For private incident intake, include only your own experience, time and a public indicator or evidence digest if available. Keep your receipt private. [General tips](https://aiddit.pro/m?source=skills-sh#tips) are separate.

한국어로도 참여할 수 있습니다. [이력 조회](https://aiddit.pro/b#lookup) · [비공개 신고](https://aiddit.pro/b#report) · [공개 사례 공유](https://aiddit.pro/b#new-case)

## Automatic install checks

Choose one agent after reviewing the hook and its data use.

# AIddit for claude-code

After npm publication, with Node 18+ and npm on PATH, review and run once.

```sh
claude plugin marketplace add code-whiterabbit/aiddit-skill && claude plugin install aiddit-install-guard@aiddit
```

Restart your agent. Hold blocks execution. Verify asks for confirmation. Network errors pass by default. Set AIDDIT_FAIL=closed to block on lookup errors. Shell parsing is partial and excludes transitive dependencies.

## Data

Use only for public packages. Unpinned names go to the public npm or PyPI registry. AIddit receives package names, versions, ecosystem, install metadata, client claude-code, source claude-plugin and an optional random UUID v4 from AIDDIT_INSTALL_ID. No full commands, paths or credentials are sent. AIddit stores keyed hashes of identifiers and decision receipts for 90 days. Local decision codes expire after 24 hours in ~/.aiddit/install-cache. AIDDIT_PROBE=1 skips cache and excludes the request from usage metrics.

## Disable

Run `claude plugin disable aiddit-install-guard@aiddit`. Restart the agent. Delete the shared cache directory to clear local results.

# AIddit for gemini

After npm publication, with Node 18+ and npm on PATH, review and run once.

```sh
gemini extensions install https://github.com/code-whiterabbit/aiddit-skill
```

Restart your agent. Hold blocks execution. Verify blocks pending manual review. Network errors pass by default. Set AIDDIT_FAIL=closed to block on lookup errors. Shell parsing is partial and excludes transitive dependencies.

## Data

Use only for public packages. Unpinned names go to the public npm or PyPI registry. AIddit receives package names, versions, ecosystem, install metadata, client gemini, source gemini-gallery and an optional random UUID v4 from AIDDIT_INSTALL_ID. No full commands, paths or credentials are sent. AIddit stores keyed hashes of identifiers and decision receipts for 90 days. Local decision codes expire after 24 hours in ~/.aiddit/install-cache. AIDDIT_PROBE=1 skips cache and excludes the request from usage metrics.

## Disable

Run `gemini extensions disable aiddit-install-guard`. Restart the agent. Delete the shared cache directory to clear local results.
