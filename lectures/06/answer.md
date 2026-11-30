# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

### 基礎

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、用語集サーバーだけに接続してツール一覧と呼び出しを確認した。
- 結果：一覧に `glossary_get_lecture_summary` が追加され、用語集サーバーのツールは2個になった。「第2回では何を学びますか？」を入力し、ローカルの検証用モデルにツールと引数を指定して実行したところ、次の呼び出しで第2回「ファインチューニングとLoRA」の要点が MCP 経由で返った。Gemini による自動選択は未検証。テストは25件すべて成功した。
  ```text
  [tool call]   glossary_get_lecture_summary({'lecture': 2})
  ```
- 気づき・疑問：エージェントは起動時にサーバーからツール一覧を取得するため、サーバー側で登録するだけで、既存のエージェントから新しいツールと引数の型を確認できた。
