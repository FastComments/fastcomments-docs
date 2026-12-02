1. 本番サイトのWordPressダッシュボードで、`Plugins > Add New` に移動し、`FastComments` を検索して、プラグインをインストールし、有効化します。
2. 左側のナビゲーションで `FastComments` をクリックし、セットアップを完了させます。コメントの同期が完了するまでページを開いたままにしておいてください。
3. 使用している `kinsta.cloud` ドメインを含む、サイトのドメインを[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)で追加します。
4. コメントをWordPressに1日1回より頻繁に同期するには、プラグインの `Advanced Settings` でより短い `Sync Interval` を選択してください。Kinstaは15分ごとにWP-Cronを実行します。

Kinstaのキャッシュ設定を変更する必要はありません。セットアップの詳細については、[WordPressガイド](/guide-installation-wordpress.html)を参照してください。