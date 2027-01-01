Pelicanはカスタムメタデータをテンプレートから利用できるようにします。このガイドのテンプレートは `comments` という名前のメタデータフィールドを読み取り、その値が `false` の場合はウィジェットを表示しません。

Markdownの記事では、ファイルの先頭にあるメタデータにフィールドを追加します:

[inline-code-attrs-start title = 'Markdown記事'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

reStructuredTextの記事では、フィールドリスト構文を使用します:

[inline-code-attrs-start title = 'reStructuredText記事'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

コメントをオフにすると、記事からウィジェットが削除されます。既存のコメントは削除されず、フィールドを削除すると再び表示されます。

コメントをデフォルトでオフにするには、`pelicanconf.py` の `DEFAULT_METADATA` にフィールドを設定し、コメントを有効にしたい各記事に `Comments: true` を追加します:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]