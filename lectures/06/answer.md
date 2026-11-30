# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
> [glossary_search_glossary]
- STEP 2 の [tool call]：
> [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
> [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
> [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
> [tool call]   aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning'})
- 気づき・疑問：
> MCPサーバーや外部ツールの利用を行っていることなどを知ると，想定よりもAIは「自動」で何でもしているわけではないということがわかった．

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：
> 基礎
- やったこと：
> get_lecture_summaryツールを利用できるようにした．
- 結果：
> 「第2回では何を学びますか？」という質問に対して，以下のようにツールを呼び出し，講義の第2回の内容を要約するような出力が確認できた．
> [tool call]   glossary_get_lecture_summary({'lecture': 2})
- 気づき・疑問：
> 出力を何でもかんでもAIに任せて自動化させるのではなく，今回のMCPサーバーの接続のように想定される質問に対する回答やツールを予め定めておくことで，不適切な出力や不正利用の成功も少しは低減できるかもしれないことを実感できた．