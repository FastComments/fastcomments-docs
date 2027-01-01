プロジェクトのルートフォルダー(`pelicanconf.py` が含まれるフォルダー)に、`theme_overrides` という名前のフォルダーを作成します。その中に、`article.html` という名前のファイルを作成します:

[inline-code-attrs-start title = 'ファイルの場所'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

フォルダーを `pelicanconf.py` に追加します:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

値はリストである必要があります。Pelican は、テーマの `templates` フォルダーを検索する前に、リストされたフォルダー内のテンプレートを検索します。

相対パスは `pelican` コマンドが実行されるフォルダーから解決されるため、プロジェクトのルートフォルダーからコマンドを実行してください。