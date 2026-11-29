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

- やったこと：
app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追記し、ツール一覧・トレース実行・テストを確認した。

- 結果：
--list-tools で glossary_get_lecture_summary が表示され、「第2回では何を学びますか?」の質問で該当ツールが呼び出されることを確認し、pytest もすべてパスした。

- 気づき・疑問：
エージェント側のコードや mcp_servers.json を一切変更しなくても、サーバー側でツールを公開するだけで起動時に一覧が取得されて使えるようになる仕組みが理解できた。
