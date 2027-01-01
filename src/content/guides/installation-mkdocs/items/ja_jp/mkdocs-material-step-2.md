Material for MkDocs には、ページコンテンツの末尾にテンプレート `partials/comments.html` が含まれています。テーマ自体のこのファイルのバージョンは空です。

以下のコードを `overrides/partials/comments.html` にコピーしてください:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

このテンプレートは、テーマによってサイトの言語に翻訳された見出しと、空のコンテナを出力します。コンテナの `data-page` 属性には、現在のページの値が保持されます:

- `urlId` はページのコメントスレッドを識別します。これはサイト内のページのパス、例えば `/guide/install/`、トップページの場合は `/` となります。ページは `comments_id` を使用して別の値を設定できます。詳細は [ページの移動または名前変更](#mkdocs-moving-pages) を参照してください。
- `url` は `site_url` から生成されるページの完全な URL です。
- `pageTitle` はモデレーションツールで表示されるページのタイトルです。

`tojson` フィルターは値をエスケープするため、タイトル内の引用符がマークアップを壊すことはありません。JSON にはダブルクォートが含まれているため、`data-page` 値の周りのシングルクォートはそのまま維持してください。

`page.url` には `site_url` で設定されたパスは含まれません。同じ FastComments アカウントでドキュメントの複数のコピー(例: バージョンごとに 1 つのフォルダ)を公開する場合、同じパスを持つページはスレッドを共有します。これらを分離するには、値にプレフィックスを追加してください。例: `"/v2/" ~ page.url`。