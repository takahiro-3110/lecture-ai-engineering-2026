# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
    - 通常のエージェント：`search_materials`
    - MCPを使うエージェント：`glossary_search_glossary`
- STEP 2 の [tool call]：
    - `glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：
    - `fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
    - `aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})`
    - `aws_aws___search_documentation({'search_phrase': 'Using versioning Amazon S3 developer guide', 'topics': ['general']})`
- 気づき・疑問：
    設定ファイルにサーバーを追加することで、エージェントが使えるツールが増えることを確認できた。途中で設定ファイルの書き方を間違えたり、通信エラーが出たりしたが、修正や再実行によって動作を確認できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
`app/mcp_server.py` に1行追加して、講義の内容を調べるツールを使えるようにした。
- 結果：
    使えるツールが7個から8個に増え、`glossary_get_lecture_summary` が追加された。「第2回では何を学びますか？」と質問すると、`glossary_get_lecture_summary({'lecture': 2})` が呼び出され、第2回の内容について回答が返ってきた。テストも21件すべて成功した。

- 気づき・疑問：
      サーバー側にツールを追加するだけで、エージェント側のプログラムを変更しなくても使えることが確認できた。
