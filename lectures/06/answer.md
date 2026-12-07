# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})
- 気づき・疑問：
  - AWS のサーバーを足すと、ツールが一度に5個（ドキュメント検索・読み込み・リージョン一覧など）増えた。設定は1行なのに、モデルに渡るツールの説明文はそのぶん増える
  - STEP 4 は、1回目の日本語の検索語では、1位が S3 のメタデータ検索の説明で、バージョニングの説明ではなかった。モデルは2回目に英語の検索語で検索し、1位の「What is Amazon S3?」の S3 Versioning の節で答えた。入力は 11,300 トークンで、STEP 2（709）の約16倍だった
  - fetch は、ページを取る前に `robots.txt` を取得していた。README にある既定の動作（自動取得を断るサイトは取らない）が、実際の通信で確かめられた

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展（Claude Code）
- やったこと：
  - 調べた日：2026年12月7日。Claude Code のバージョンは 2.1.325
  - 参照した公式ドキュメント：https://code.claude.com/docs/en/mcp （「Installing MCP servers」「MCP installation scopes」「Project scope」の節）
  - 手元の Claude Code で、演習と同じ3つのサーバー（glossary・fetch・aws）を `claude mcp add --scope project` で登録し、書き出された `.mcp.json` を演習の設定と見比べた。演習の `app/mcp_servers.json` をそのまま `.mcp.json` として置いた場合の動きも `claude mcp list` で確かめた（作業用の空フォルダで行い、終わったら消した）
- 結果：

  | 調べること | 演習（`app/mcp_servers.json`） | Claude Code |
  |---|---|---|
  | 設定を書く場所 | `app/mcp_servers.json` を手で書く。読むのは `app/mcp_agent.py` だけ | `claude mcp add` で登録する。local・user スコープは `~/.claude.json`、project スコープはプロジェクト直下の `.mcp.json` に書かれる |
  | コマンドで起動 | `"command"` と `"args"` | 同じキーに加えて `"type": "stdio"` が付く。コマンドは `claude mcp add glossary -- uv run python -m app.mcp_server` |
  | URL で接続 | `{"url": "..."}` だけ | `"type": "http"` と `"url"`。コマンドは `claude mcp add --transport http aws https://...`。ほかに `sse`（非推奨）・`ws`、認証用の `headers` がある |
  | 有効になる範囲 | このリポジトリのエージェントだけ | local：今のプロジェクト・自分だけ（既定）。project：今のプロジェクト・リポジトリで共有。user：全プロジェクト・自分だけ。同じ名前なら local → project → user の順に優先し、項目は混ぜない |

  `claude mcp add --scope project` で書き出された `.mcp.json`（抜粋）：

  ```json
  "glossary": {"type": "stdio", "command": "uv", "args": ["run", "python", "-m", "app.mcp_server"], "env": {}},
  "aws": {"type": "http", "url": "https://knowledge-mcp.global.api.aws"}
  ```

  演習の設定をそのまま `.mcp.json` に置いて `claude mcp list` を実行した結果：

  ```text
  glossary: uv run python -m app.mcp_server - ⏸ Pending approval (run `claude` to approve)
  fetch: uvx mcp-server-fetch==2026.11.11 --no-readability-js - ⏸ Pending approval (run `claude` to approve)
   └ [Warning] [aws] mcpServers.aws: Skipped — MCP server "aws" has a "url" but no "type"; add "type": "http" (or "sse" / "ws") to this entry
  ```

- 気づき・疑問：
  - 形はほぼ同じで、`mcpServers` の下にサーバー名を並べる。ただし URL のサーバーは `"type"` がないと Claude Code では読み飛ばされる。演習の設定を写すときは、`aws` に `"type": "http"` を足す必要がある
  - Claude Code は、リポジトリに置かれた `.mcp.json` のサーバーをすぐには起動せず、承認を待つ（上の `Pending approval`）。演習の補足にあった「信頼できるサーバーか確認してから足す」を、ツールの側で強制している。演習のエージェントには、この確認がない
  - 設定の置き場所が3つ（local・project・user）あり、チームで共有するかどうかで選ぶ。演習の設定ファイルは、Claude Code でいう project スコープにあたる
  - ツール名は、演習が `glossary_search_glossary`（サーバー名 + `_` + ツール名）なのに対し、Claude Code は `mcp__<サーバー名>__<ツール名>` の形になる（ドキュメントの「Tools with names longer than 128 characters」の節に例がある）。どちらも、ツール名の前にサーバー名が付く
