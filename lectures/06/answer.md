# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：STEP4で質問した際、AWSのMCPサーバーで実行することを明示的に示していないが、AWSのMCPサーバーで実行されていることに驚いた。この場合、内部では初めからAWSのMCPサーバーで実行されたのか、ローカルのsearch_glossaryに存在しないことを確認した上でAWSのMCPサーバーが使用されたのか、疑問に思った。また、STEP3ではモデル応答が2回だったが、STEP4ではモデル応答が3回だったため、この1回の差はどこで生じているのか疑問に思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加した。
- 結果：list-toolsを確認した際、get_lecture_summaryが追加されていた。"第2回では何を学びますか？ "という問いに回答する際、get_lecture_summaryが使用されていた。
- 気づき・疑問：エージェント側を変更しなくても、サーバーにツールを追加すればツールは適切に使用されることがわかった。演習の際と同様の疑問になるが、今回の問いに対してget_lecture_summaryが使用されていたが、どのようにして適切なツールが選ばれるのか、その仕組みが疑問である。