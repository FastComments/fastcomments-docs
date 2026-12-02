1. WP Engine環境のWordPress管理画面で、`Plugins > Add Plugin`に移動し、`FastComments`を検索して、プラグインをインストールおよび有効化します。
2. 管理メニューの`FastComments`をクリックし、セットアップを完了します。
3. サイトのドメインと、テストに使用する任意の環境の`environmentname.wpenginepowered.com`ドメインを、[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に追加します。
4. WordPress管理画面の`WP Engine > Caching > Clear All Caches`からページキャッシュをクリアし、キャッシュされたページでもウィジェットが読み込まれるようにします。
5. WP Engine User Portalで、環境の`Utilities`ページにある`Alternate cron`を有効にし、コメントの同期がスケジュールどおりに実行されるようにします。