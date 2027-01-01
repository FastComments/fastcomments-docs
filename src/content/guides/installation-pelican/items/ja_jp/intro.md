このガイドでは、Pelicanで構築されたサイトの記事にFastCommentsのライブコメントウィジェットを追加する方法を説明します。

Pelicanは静的ページを生成し、コメントを保存しません。デフォルトのテーマ `notmyidea` にはDisqusのサポートが組み込まれています。サイトでこれを使用している場合は、[Disqusコメントの削除](#pelican-remove-disqus) を参照してください。

このガイドの方法では、Pelicanの `THEME_TEMPLATES_OVERRIDES` 設定を使用して、プロジェクト内のフォルダーからテーマの記事テンプレートを拡張します。インストールされたテーマは編集されないため、テーマを更新しても変更は保持されます。

このガイドにはFastCommentsアカウントが必要です。[こちらからアカウントを作成できます。](https://fastcomments.com/auth/tenant-signup?packageId=flex)