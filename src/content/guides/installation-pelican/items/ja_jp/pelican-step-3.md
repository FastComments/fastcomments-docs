プロジェクトのルートフォルダからサイトを生成し、ローカルサーバーを起動します:

[inline-code-attrs-start title = 'サイトをプレビューする'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

`http://localhost:8000/` で記事を開きます。記事の下にウィジェットが表示されます。

`--autoreload` オプションは、コンテンツ、設定ファイル、テーマを監視します。ただし `THEME_TEMPLATES_OVERRIDES` 内のフォルダは監視しないため、`theme_overrides/article.html` を編集した後はコマンドを再起動してください。

#### 開発環境と本番環境における SITEURL

`pelican-quickstart` で作成したプロジェクトには、2つの設定ファイルがあります:

- `pelicanconf.py` はローカル開発用で、`SITEURL = ""` が設定されています。テンプレートは `url` を省略し、ウィジェットはブラウザ上のページのアドレスを使用します。
- `publishconf.py` は公開サイト用です。このファイルの `SITEURL` に、`https://` を含み末尾にスラッシュを付けないサイトのアドレスを設定してください。

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` は `pelicanconf.py` から設定をインポートするため、`THEME_TEMPLATES_OVERRIDES` を繰り返す必要はありません。

`publishconf.py` を使って本番用のサイトを生成し、いつも通りのワークフローで `output` フォルダをデプロイします:

[inline-code-attrs-start title = '本番サイトを生成する'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

記事の `urlId` は両方のバージョンで同じであるため、ローカルプレビューで投稿されたコメントは、公開された記事のスレッドに追加されます。