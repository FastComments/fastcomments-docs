ページのコメントスレッドは [urlId](/guide-customizations-and-configuration.html#url-id) によって識別されます。このガイドのテンプレートは、ページのパスから urlId を生成します。ページのタイトルやサイトのドメインを変更しても、スレッドには影響しません。

Markdown ファイルの名前を変更したり移動したりした場合、または `use_directory_urls` の設定を変更した場合には、パスが変わります。その場合、ページは新しい空のスレッドを読み込みます。既存のコメントは以前のパスの下に保持されます。

ページを移動する際にスレッドを維持するには、移動したページのフロントマターで `comments_id` を以前のパスに設定します:

[inline-code-attrs-start title = '移動したページのフロントマター'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

値は、先頭と末尾のスラッシュを含めて、以前の `urlId` と完全に一致している必要があります。`docs/guide/install.md` から生成されたページの場合、値は `/guide/install/` です。`use_directory_urls` が `false` の場合、値は `/guide/install.html` です。

`comments_id` はこのガイドのテンプレートで定義されるプロパティであり、MkDocs の設定ではありません。同じ `comments_id` を持つ 2 つのページは、同じスレッドを表示します。