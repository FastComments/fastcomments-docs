1. WP Engine環境のWordPress管理画面で、`Plugins > Add Plugin`に移動し、`FastComments`を検索して、プラグインをインストールおよび有効化します。
2. 管理メニューの`FastComments`をクリックし、セットアップを完了します。
3. サイトのドメインと、テストに使用する環境の`environmentname.wpenginepowered.com`ドメインを、[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に追加します。
4. WordPress管理画面の`WP Engine > Caching > Clear All Caches`からページキャッシュをクリアし、キャッシュされたページにウィジェットが読み込まれるようにします。
5. [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings)ページで、コメントの承認方法とスパムの処理方法を選択します。
6. [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators)ページで、コメントをレビューする担当者を追加します。
7. WP Engineユーザーポータルで、環境の`Utilities`ページにある`Alternate cron`を有効にし、コメントの同期がスケジュールどおりに実行されるようにします。