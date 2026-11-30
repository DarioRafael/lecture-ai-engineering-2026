# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`（`[server] glossary: コマンドで起動（uv run python -m app.mcp_server）`、モデルに見えているツール: 1 個）
- STEP 2 の [tool call]：
  `[tool call]   glossary_search_glossary({'query': '3レベル'})`
  （`[usage] 入力 709 tokens / 出力 190 tokens / モデル応答 2 回`。The answer listed 基礎・実装・発展 from the glossary.）
- STEP 3 の [tool call]：
  `[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
  `[tool call]   glossary_search_glossary({'query': 'MCP'})`
  （`[usage] 入力 10,289 tokens / 出力 151 tokens / モデル応答 3 回`。After adding `fetch`, the list showed `fetch_fetch`.）
- STEP 4 の [tool call]：
  `[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング', 'topics': ['general']})`
  `[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Versioning configuration Amazon S3 bucket features'})`
  （`[usage] 入力 11,391 tokens / 出力 136 tokens / モデル応答 3 回`。After adding `aws`, the list grew to 7 tools: `aws_aws___read_documentation`, `aws_aws___search_documentation`, `aws_aws___list_regions`, `aws_aws___get_regional_availability`, `aws_aws___retrieve_skill`.）
- 気づき・疑問：
  - Adding a few lines to `app/mcp_servers.json` was enough to give the agent new tools; the agent code did not change. The tool list is asked from each server every time the agent starts.
  - In STEP 3 the model also searched the glossary for "MCP", although the question only asked for a summary of the page, because INSTRUCTIONS say to check the glossary first.
  - In STEP 4 the answer ended with 「関連する回：…AWS関連回」, a lecture that does not exist. The instruction to always show the related lecture made the model invent one when the topic is outside the course.
  - The external tools brought many more input tokens (about 10–11k against 709 in STEP 2), and the question in STEP 4 was sent to AWS.
  - Outputs: `lectures/06/traces/`.

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展（Claude Code の MCP サーバー設定を調べ、`app/mcp_servers.json` と比べる）
- やったこと：
  - Software: **Claude Code**.
  - Official documentation: https://code.claude.com/docs/en/mcp (checked on 2026-11-30).
  - Compared the 4 points (where the settings are written, starting by command, connecting by URL, scope) with `app/mcp_servers.json` from the exercise.
- 結果：

  | 調べること | Claude Code | 演習の `app/mcp_servers.json` |
  |---|---|---|
  | 設定を書く場所 | Registered with the command `claude mcp add`, or written by hand. Local scope (default): `~/.claude.json`, under the project's path. Project scope: `.mcp.json` in the project root. User scope: `~/.claude.json`. Managed with `claude mcp list` / `get` / `remove` and `/mcp` inside Claude Code. | One file in the repository, `app/mcp_servers.json`, read by `app/mcp_agent.py`. No command to register. |
  | コマンドで起動する書き方 | `claude mcp add <name> -- <command> [args...]` (options such as `--env KEY=value` go before `--`). JSON: `{"type": "stdio", "command": "...", "args": [...], "env": {...}}` | `{"command": "uv", "args": ["run", "python", "-m", "app.mcp_server"]}` (no `type`) |
  | URL で接続する書き方 | `claude mcp add --transport http <name> <url>` (headers with `--header`). JSON: `{"type": "http", "url": "...", "headers": {...}}`. An entry with `url` but no `type` is a configuration error. SSE is deprecated. | `{"url": "https://knowledge-mcp.global.api.aws"}` (no `type`, no headers) |
  | 有効になる範囲 | Chosen with `--scope local / project / user`. Local: this project only, private. Project: this project, shared with the team through version control (`.mcp.json`). User: all my projects, private. Servers from a project `.mcp.json` need approval in an interactive session before they are used. | Only this repository and only for `app/mcp_agent.py`; the file is committed, so everyone who clones the repository gets it. No approval step. |

  - **Same:** the top-level key `mcpServers`, one entry per server name, and the keys `command`, `args`, `url`. A stdio entry from the exercise would almost fit in Claude Code's `.mcp.json`.
  - **Different:**
    - Claude Code adds `type` (`stdio`, `http`, …). The exercise's `aws` entry, with `url` and no `type`, would be a configuration error in Claude Code.
    - Claude Code has 3 scopes and a CLI to register servers. The exercise has one file in the repository.
    - Claude Code asks for approval before using servers defined by the project, because a cloned repository could add any server. The exercise starts every server in the file without asking.
    - Claude Code supports `env` and `headers` for secrets and authentication. The exercise does not need them.
- 気づき・疑問：
  - The same idea (a list of servers under `mcpServers`) is shared, so a configuration can move between tools with small changes, but details such as `type` matter.
  - The approval step in Claude Code matches the warning in the exercise: check who provides a server before adding it, because a configuration file can start programs on my computer.
  - Settings change between versions, so I wrote the date and the URL of the page I checked.
  - Question: should a course repository use the project scope (shared file) like the exercise, or should each student keep servers in a private scope?
