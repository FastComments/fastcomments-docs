本番環境でセットアップを実行してください。本番環境のデータベースには、サイトの現在のコメントが含まれているためです。

WordPressの管理画面で、メニューの `FastComments` をクリックします。セットアップには、管理者など `manage_options` 権限を持つユーザーが必要です。セットアップでは、アカウントがEU内にあるかどうかの確認、サイトとFastCommentsアカウントの接続、そしてサイトの既存のWordPressコメントのアップロードが行われます。アップロードが完了するまで、セットアップページを開いたままにしてください。各セットアップステップについては [WordPressガイド](/guide-installation-wordpress.html) で説明されています。

サイトがまだ公開されていない場合は、セットアップを実行する前にカスタムドメインをプライマリドメインとして設定してください。プラグインは接続時にサイトのアドレスを記録し、後でアドレスが変更されると、管理者が確認するまで同期が一時停止されます。詳細は [Environments and Data Sync](#wordpress-vip-environments) を参照してください。

#### ネイティブのWordPressコメント

セットアップが完了すると、テーマのコメントセクションの代わりにFastCommentsウィジェットが表示されます。`wp-comments-post.php` へのリクエストやWordPress REST API経由でのコメント作成は、`403` レスポンスで拒否されます。コメントはFastComments内でモデレートされ、WordPress管理画面メニューの `Comments` 項目は `FastComments` に置き換えられます。

Akismetなど、ネイティブのWordPressコメントフォームをフィルタリングするスパム対策プラグインは、FastComments経由で投稿されたコメントをチェックしません。FastCommentsには独自の [スパム検出](/guide-moderation.html#spam-detection) 機能があります。

WordPressで `Allow comments` がオフになっている投稿では、テーマがその投稿のコメントテンプレートを出力する場合、既存のコメントは読み取り専用として表示されます。