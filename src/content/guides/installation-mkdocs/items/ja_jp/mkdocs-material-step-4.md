ステップ2のテンプレートは、`comments` プロパティが `true` であるページにウィジェットを表示します。

#### 単一ページ

ページのMarkdownファイルの先頭にあるfront matterに `comments: true` を追加します:

[inline-code-attrs-start title = 'ページのFront Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### フォルダ内のすべてのページ

metaプラグインは、フォルダとそのサブフォルダ内のすべてのページにfront matterを適用します。Material for MkDocs 9.6.0以降に含まれています。`mkdocs.yml` で有効にします:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocsは、`plugins` 設定が存在しない場合にのみ `search` プラグインをデフォルトで有効にするため、検索バーを維持するには `search` を明示的にリストしてください。

フォルダ内に `.meta.yml` という名前のファイルを作成します。例: `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

フォルダ内の特定のページでコメントを無効にするには、そのページのfront matterで `comments: false` を設定します。

#### すべてのページ

metaプラグインを使わずにすべてのページにコメントを表示するには、`overrides/partials/comments.html` の最初の行を以下に置き換えます:

[inline-code-attrs-start title = 'すべてのページの条件'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

front matterで `comments: false` を設定したページにはウィジェットは表示されません。blogプラグインが生成する投稿一覧ページは、comments partialを含まないテンプレートを使用するため、ウィジェットはブログ投稿に表示され、一覧ページには表示されません。

#### サイトをプレビューする

`mkdocs serve` でローカルサーバーを起動し、コメントが有効になっているページを開きます。ページコンテンツの下にウィジェットが表示されます。

ローカルプレビューと公開サイトではページに同じ `urlId` が使用されるため、プレビューで投稿されたコメントは公開ページのスレッドに追加されます。