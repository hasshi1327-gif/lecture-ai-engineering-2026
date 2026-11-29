# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 Versioning overview'})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：- MCPサーバー側のファイル `app/mcp_server.py` を編集し、末尾に `server.tool()(tools.get_lecture_summary)` を追記して公開ツールを追加した（エージェント側のコード `app/mcp_agent.py` は変更せず）。`git status` を実行し、変更されたファイルを確認した。`uv run python -m app.mcp_agent --list-tools` を実行し、エージェントが認識しているツール一覧を確認した。`uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"` を実行し、追加したツールが呼び出されるか動作とトレースを確認した。`uv run pytest -q` を実行し、既存のテストを含めてすべてパスすることを確認した。
- 結果：ツール一覧の確認：モデルに見えている全8個のツールの中に、追加した `glossary_get_lecture_summary` が表示されることを確認できた。動作確認（トレース）：「第2回では何を学びますか？」という質問に対し、エージェントが `glossary_get_lecture_summary({'lecture': 2})` を自律的に呼び出し、第2回の講義要点（ファインチューニングとLoRA）を取得して正確に回答できた。テスト結果：`21 passed in 4.43s` となり、すべてのテストが正常に通過した。変更ファイルの確認（git status）：`app/mcp_server.py` の変更に加え、他の演習作業による `app/mcp_servers.json` と `lectures/06/answer.md` の変更が確認された。
- 気づき・疑問：エージェント側の実装を一切書き換えなくても、サーバー側でツールを公開するだけでエージェント起動時に動的にツール一覧が取得・認識されるMCPの仕組みを実感できた。
