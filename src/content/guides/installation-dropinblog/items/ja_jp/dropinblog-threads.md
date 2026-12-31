スニペットはすべての投稿で同じであり、FastCommentsは各投稿に対して個別のスレッドを保持します。デフォルトでは、ウィジェットはページのアドレスによってスレッドを識別します。DropInBlogの投稿には独自のアドレスがあります。例えば、JS埋め込みを使用しているサイトでは `https://example.com/blog/?p=my-first-post` のようになり、各投稿にはそれぞれのコメントが表示されます。

投稿のスラッグを変更したり、ブログを別のアドレスに移動したり、`?p=` を使わないクリーンなURLを投稿に与えるDropInBlogのSEO Superchargerを有効にしたりすると、そのアドレスが変わります。すると、その投稿には新しい空のスレッドが表示され、既存のコメントは古いアドレスに紐付いたままになります。既存のコメントを新しいアドレスに移行するには、[ページの移行](/guide-migrations.html#migrating-pages) を参照してください。ブログ全体が新しいドメインに移行する場合は、[ドメインの移行](/guide-migrations.html#migrating-domains) を参照してください。

スレッドの識別方法の詳細や、固定の `urlId` を設定する方法については、[コメントとページ・記事の紐付けの仕組み](/guide-customizations-and-configuration.html#url-id) を参照してください。