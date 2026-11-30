# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： search_glossary
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：  
aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})

- 気づき・疑問：　リスクはあるものの、外部のサーバを使えるようにできる仕組みは便利だと思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：演習で使った用語集の MCP サーバーに get_lecture_summary というツールを付け加える。
- 結果：ツール一覧を表示させると、ツールが一つ増えて8個になり、 get_lecture_summary の説明が表示されるようになった。また、講義の内容について質問すると、get_lecture_summary が呼ばれて回答を返していた。 
- 気づき・疑問：モデルは変わらなくても、後から追加されたサーバやツールを適切に使ってエージェントの性能を上げることもできると実感できた。
