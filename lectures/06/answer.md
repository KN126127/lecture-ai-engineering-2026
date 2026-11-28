# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：AWSのドキュメントは普通にウェブ検索してきたら出てこないのか、なぜわざわざfetchじゃなくてMCPかますのかという疑問を持った。この点についてQuriに質問したところ、fetchはURL決め打ちの際に有効、また、AWS公式情報を中心にかつ簡潔に調べたいならAWSのMCPサーバが有効であるとのことであった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyに以下の 1 行を追加。
    server.tool()(tools.search_glossary)
- 結果：
    ①app.mcp_agent --list-toolsを実行した結果、モデルに見えているツールが１つ追加され、以下の説明が加わった。
    [glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。
  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}

    ②app.mcp_agent --trace \"第2回では何を学びますか? "を実行した結果、[glossary_get_lecture_summary]が呼び出され、以下のtraceが確認された。
    [tool call]   glossary_get_lecture_summary({'lecture': 2})
    [tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA
- 気づき・疑問：講義でも言及があったが、類似するサーバーをたくさん立ち上げる、あるいは問いかけがばっくりしすぎていると、モデルが選択を誤ることが推測された。自分が何のMCPを呼んでいるのか、その機能は何か、を把握することが、うまく付き合うコツであろうと考えた。
