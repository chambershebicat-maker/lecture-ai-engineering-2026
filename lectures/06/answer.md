# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
aws_aws___search_documentation({'search_phrase': '"Versioning" "Amazon S3" what is', 'topics': ['general']})
- 気づき・疑問：

## 宿題
- 取り組んだレベル：基礎
- やったこと：
1：app/mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加し、サーバーからget_lecture_summaryツールを呼び出す準備
2：--list-toolsでツールの呼び出しを確認
3：--trace でtoolcallを確認
4：コードテストを実行
- 結果：
2：以下が出力
[glossary_get_lecture_summary]
指定した回（1始まりの整数）の講義の要点を返す。
3：以下が出力
--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
4：以下が出力
.....................                                                                                                             [100%]
21 passed in 5.17s
- 気づき・疑問：
演習でコードを実行する前段階ではピンと来ていなかったですが
実際にエージェント側に呼び出しのための一行を追加するだけでよいというのは
過去の演習での苦労を考えると非常に簡易で楽な方法だと思いました。
自分で複数のサーバを立てる方法もあるのでしょうが
コストと相談してエージェント内で実装するかサーバを立てるかを判断する必要があると考えると
エージェントさえ作ればよいというものでもない、違った視点も必要だと感じました。