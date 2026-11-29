# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に server.tool()(tools.get_lecture_summary) を1行書き足した。git status で、変更したのは app/mcp_server.py だけで、エージェント側（app/mcp_agent.py、app/mcp_servers.json）は変えていないことを確認した。
- 結果：「第2回では何を学びますか？」と --trace 付きで質問すると、[tool call] に glossary_get_lecture_summary({'lecture': 2}) が出て、書き足したツールが呼ばれた。回答は第2回の要点（ファインチューニングとLoRA）に沿った内容で、モデル応答は2回、入力 1,274 tokens / 出力 161 tokens だった。uv run pytest -q は（○○） passed。
- 気づき・疑問：エージェント側を変えなくても新しいツールが使えたのは、エージェントが起動のたびにサーバーへツールの一覧を問い合わせているからだと分かった。ツール名の頭には、設定ファイルに書いたサーバー名「glossary_」が付いていた。