1. [Add the Plugin to the Repository](#wordpress-vip-add-plugin) の説明に従って、FastComments プラグインをアプリケーションの wpcomvip GitHub リポジトリの `/plugins` ディレクトリに追加します。
2. `/client-mu-plugins/plugin-loader.php` に `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );` を追加して、プラグインを有効化します。
3. 本番データベースのコピーが本番のコメントスレッドに投稿されないようにするため、[Environments and Data Sync](#wordpress-vip-environments) の説明に従って、`/vip-config/vip-config.php` で非本番環境向けに `FASTCOMMENTS_SAFE_MODE` を定義します。
4. 変更を非本番環境にデプロイするブランチにマージしてテストし、その後、本番環境にデプロイするブランチにマージします。
5. 本番環境の WordPress 管理画面で、メニューの `FastComments` をクリックし、セットアップを完了します。
6. [ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains) でサイトのドメインを追加します。
7. 新しいコメントセクションをすぐに表示する必要がある投稿のページキャッシュをパージします。その他のページは、キャッシュエントリの有効期限が切れたときに更新されます(デフォルトでは 30 分後)。