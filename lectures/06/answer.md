# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials, search_glossary, 
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：講義中にも注意がありましたが、やはり業務に用いる場合には、安全性が確認されているサーバのみへのアクセスとする必要があると考えます

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyのTODOの下に、server.tool()(tools.get_lecture_summary)を追加しました
- 結果：[glossary_get_lecture_summary]以下が増加しました
- 気づき・疑問：サーバ側のみ変更することにより、アクセスする各エージェント側は変更せずともアップデート可能と理解しました
