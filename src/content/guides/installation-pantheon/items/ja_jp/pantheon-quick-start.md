コードはDev環境に追加され、TestとLiveにデプロイされます。各環境にはそれぞれ独自のデータベースがあるため、プラグインやモジュールは各環境で有効化および設定する必要があります。

#### WordPress

1. Dev環境をSFTP接続モードに設定し、DevサイトのWordPressダッシュボードの `Plugins > Add New` からFastCommentsプラグインをインストールし、Pantheon Site Dashboardで変更をコミットします。
2. コードをTestとLiveにデプロイし、Liveでプラグインを有効化します。
3. LiveでFastCommentsのセットアップを実行します。
4. 必要に応じて、プラグインの `Advanced Settings` で `Sync Interval` として `Every hour` を選択します。Pantheon Cronは1時間に1回WP-Cronを実行します。

#### Drupal

1. サイトリポジトリのローカルクローンで `composer require drupal/fcom` を実行し、`composer.json` と `composer.lock` をコミットしてDevにプッシュします。
2. `terminus drush <site>.dev -- en fastcomments -y` でモジュールを有効化し、`/admin/config/content/fastcomments` で設定します。
3. コードをTestとLiveにデプロイし、各環境でモジュールを有効化および設定します。

#### 共通

サイトのカスタムドメインと、使用している `pantheonsite.io` ドメインを[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に追加します。Global CDNの設定を変更する必要はありません。