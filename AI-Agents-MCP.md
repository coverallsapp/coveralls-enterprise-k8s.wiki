# Connect an AI agent to Coveralls (MCP)

> Mirrors Task 9 of the `USERS_GUIDE.md` that ships inside the chart. Requires app `v4.1.44`+ (chart `v0.2.25`+ deploys it by default). No chart change.



Coveralls Enterprise includes an MCP server. MCP (Model Context Protocol) is the open standard AI agents use to call a product's tools. Once connected, an agent can answer questions such as "which teams are below our coverage target?", "which lines of this file lost coverage?" or "is build 1234 done, and which parallel job is missing?" directly from your Coveralls data. Everything the server offers is **read-only**, and it never returns your source code: the agent already has that in the engineer's checkout.

The server lives at `https://<HOST>/mcp` on your existing web pods. Nothing to install on your side beyond one entry in your agent's or gateway's configuration.

### 1. Create a token

Decide which Coveralls user the agent acts as. The tools see exactly the repos that user can see, so for a shared gateway use a service account that can see the repos you want reported. Sign in as that user, open **Account** (top right) → **Personal Access Tokens**, create a token and copy it; it is shown once.

### 2. Point your gateway or client at Coveralls

**BiFrost** (`config.json`, or **MCP Gateway → Add MCP Server** in its dashboard):

```json
{
  "mcp": {
    "client_configs": [
      {
        "name": "coveralls",
        "connection_type": "http",
        "connection_string": "https://<HOST>/mcp",
        "auth_type": "headers",
        "headers": {"Authorization": "Bearer <TOKEN>"},
        "tools_to_execute": ["*"],
        "needs_session_stickiness": false
      }
    ]
  }
}
```

Then allow the `coveralls` client on the virtual keys your engineers use (BiFrost shows the tools as `coveralls-<tool>`).

**Claude Code:**

```bash
claude mcp add --transport http coveralls https://<HOST>/mcp --header "Authorization: Bearer <TOKEN>"
```

**Cursor, Claude Desktop and other clients:** add an HTTP (Streamable HTTP) MCP server with the URL `https://<HOST>/mcp` and the header `Authorization: Bearer <TOKEN>`.

### 3. Verify

```bash
curl -s -X POST https://<HOST>/mcp \
  -H "Authorization: Bearer <TOKEN>" -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
# expect a JSON answer listing seven tools: list_repos, get_repo_coverage, get_build,
# list_files, list_directories, get_file_coverage, get_owner_coverage
```

A missing or wrong token answers HTTP 401.

### What the agent can ask

| Tool | The question it answers |
|---|---|
| `list_repos` | Which repos can this token see, and what is each one's latest coverage? |
| `get_repo_coverage` | What is this repo's coverage on a branch, per branch and per subproject? |
| `get_build` | Is this build done, what did it report, and how does it compare with its base build? |
| `list_files` | Which files in a build are lowest, changed, or left uncovered lines? |
| `list_directories` | Which folders in a build are weakest? |
| `get_file_coverage` | Which lines of this file are covered, and which lines lost or gained coverage? |
| `get_owner_coverage` | Is each owner (team or person) meeting its coverage target? |

The agent reads each tool's full description and inputs from the server, so your engineers can simply ask "what can you tell me from Coveralls?".

### Coverage per owner (team or person)

`get_owner_coverage` reports coverage per owner, in the sense of a CODEOWNERS file: a team or one person. Tell the agent what each owner is responsible for: whole repos, parts of a repo written as CODEOWNERS patterns with the owner names removed (for example `/planning/`, `*.py`, `docs/`), or one of your subprojects (a parallel job, named by its flag), in any mix, across as many repos as you like. Or point the agent at a repo's CODEOWNERS file: each line becomes one part, owned by every name on that line. Each repo is reported on its default branch unless you name another branch for it. The answer is organized by repo under each owner: one row per part, a total per repo and a total per owner, each with the change since the base build. A file counts once per repo; a part of the code with two owners counts for both. Add a `threshold` per owner to get pass or fail against your target. If one of an owner's repos has no finished build on that branch, the agent is told so and the owner gets no pass or fail, because part of its code was not measured. Coveralls stores neither the owners nor the targets.

### Settings (optional, environment variables on the web pods)

| Variable | Default | Meaning |
|---|---|---|
| `COVERALLS_MCP_ENABLED` | `true` | `false` turns the endpoint off (answers 404). |
| `COVERALLS_MCP_MAX_CONCURRENT` | `2` | Concurrent agent requests per web pod. Beyond it, requests get HTTP 503 with `Retry-After: 2`, which gateways retry. Raise it if you add web replicas. |
| `COVERALLS_MCP_STATEMENT_TIMEOUT_MS` | `10000` | Database time limit per tool call. |
| `COVERALLS_MCP_MAX_FILES_PER_BUILD` | `100000` | Builds with more files than this are reported as unavailable by the per-team tool (the other tools are unaffected). |
| `COVERALLS_MCP_ALLOWED_HOSTS` | empty | Optional comma-separated `Host` allow-list. Empty means no Host check. |
| `COVERALLS_MCP_ALLOWED_ORIGINS` | empty | Extra browser origins to accept. Gateways and command-line clients send no Origin and are always accepted. |

Set them with `--set` on the web environment the same way as other variables in your values file, or ask us for the values snippet.

---

# Part 2 — Common Issues (and Fixes)

