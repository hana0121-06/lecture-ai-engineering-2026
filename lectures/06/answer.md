# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'}), aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：mcp_server.jsonを書き足すことで、サーバーのツールをエージェントから使うことができた。関数呼び出しは、コードの中やbashで行うことしか経験になかったため、サーバーから呼べることが不思議に感じた。ただ、ツールの中身をある程度把握しておかないと意図しない書き換えが生じるのではないかと考えた。ただ、エージェントが外の世界とつながる面に関してはとても便利で、よりエージェントが賢くなるため、適切に利用していきたい。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：第三回で作成したmake_quizをapp/mcp_server.pyで公開した
- 結果：
＜範囲内＞引数が範囲内のとき、クイズを返した。
＜範囲外＞
範囲外のとき、範囲外ということとクイズを作れる範囲を示していた。
- 気づき・疑問：自分でツールを追加するのが想像より容易にできて驚いた。MCPサーバーを簡単に導入でき、これを用いることでツールの呼び出しを簡単に行うことができ、さらにエージェントを賢くできると実感した。
