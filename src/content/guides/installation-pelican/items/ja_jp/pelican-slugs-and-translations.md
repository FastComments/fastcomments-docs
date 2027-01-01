テンプレートは、記事のスラッグをコメントスレッドの [urlId](/guide-customizations-and-configuration.html#url-id) として使用します。記事の日付やカテゴリが変更された場合や、`ARTICLE_URL` 設定を変更した場合でも、スレッドは記事に紐付いたままです。

#### スラッグの変更

デフォルトでは、記事にスラッグが設定されていない場合、Pelican はタイトルからスラッグを生成します。タイトルを変更するとスラッグも変わり、記事には新しい空のスレッドが読み込まれます。スラッグを固定するには、記事のメタデータで `Slug` フィールドを設定してください:

[inline-code-attrs-start title = 'スラッグを固定した記事'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

以前のスラッグの下に投稿されたコメントは、そのスラッグの下に保持されます。

#### 翻訳された記事

Pelican は、同じスラッグを持ち `lang` の値が異なる記事を互いの翻訳として扱います。翻訳はスラッグを共有するため、記事のすべての言語バージョンで同じコメントスレッドが表示されます。

言語ごとに個別のスレッドを設けるには、`theme_overrides/article.html` の `urlId` 行を以下のように置き換えてください:

[inline-code-attrs-start title = '言語ごとに1つのスレッド'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

この選択は、サイトがコメントを受け取る前に行ってください。後から `urlId` の形式を変更すると、記事が既存のスレッドから切断されてしまいます。

`ARTICLE_TRANSLATION_ID` を `slug` 以外のフィールドに設定した場合、翻訳ごとに異なるスラッグを持つことができ、各スラッグがそれぞれ独自のスレッドを持ちます。