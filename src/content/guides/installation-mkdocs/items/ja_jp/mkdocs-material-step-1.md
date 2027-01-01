プロジェクトのルートフォルダー(`mkdocs.yml`が含まれるフォルダー)に、以下のフォルダーと空のファイルを作成します:

[inline-code-attrs-start title = 'ファイルの配置場所'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

以下の設定を `mkdocs.yml` に追加します:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

これらの設定を、ファイルに既に存在する設定とマージしてください。`custom_dir` が既に設定されている場合は、`overrides` の代わりに既存のフォルダーを使用してください。

- `site_url` はサイトが公開されるアドレスです。MkDocs はこれを使って各ページの完全な URL を生成し、FastComments は通知メールやモデレーションページ内のリンクにそれを使用します。インスタント読み込み(`navigation.instant`)にもこの設定が必要です。
- `custom_dir` はテンプレートのオーバーライドを含むフォルダーです。この中のファイルは、同じパスのテーマファイルを置き換えます。
- `extra_javascript` のパスは `docs` フォルダーからの相対パスです。