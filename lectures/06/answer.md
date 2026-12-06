# 第6回 解答

## 演習

- STEP 1 のツールの名前：
  search_materials

- STEP 2 の [tool call]：
  [tool call]   glossary_search_glossary({'query': '3レベル'})

- STEP 3 の [tool call]：
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})

- STEP 4 の [tool call]：
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})

- 気づき・疑問：
  MCPでは、設定ファイルにサーバーを追加するだけで新しいツールを利用できることを確認した。講義用の独自ツール、Webページ取得ツール、AWSドキュメント検索ツールなどを自由に組み合わせることができ、質問内容に応じて適切なツールが自動的に選択されることが分かった。また、mcp_servers.jsonの構文に誤りがあるとサーバーを認識できないため、設定ファイルの記述が重要であることを学んだ。

## 宿題

- 取り組んだレベル：
  基礎

- やったこと：
  app/mcp_server.pyに server.tool()(tools.get_lecture_summary) を追加し、get_lecture_summaryをMCPサーバーで公開した。

- 結果：
  uv run python -m app.mcp_agent --trace "第2回では何を学びますか？" を実行し、[tool call] glossary_get_lecture_summary({'lecture': 2}) が呼び出されることを確認した。また、uv run pytest -q を実行し、21件のテストがすべて成功した。

- 気づき・疑問：
  MCPサーバー側でツールを公開するだけで、エージェント側のコードを変更しなくても利用できることを確認した。MCPにより、ツール提供側と利用側を疎結合に保ったまま機能を拡張できることが理解できた。