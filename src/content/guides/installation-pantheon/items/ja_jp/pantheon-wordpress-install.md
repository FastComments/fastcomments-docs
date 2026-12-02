Pantheonでは、コードの追加や変更はDev環境(およびMultidev環境)でのみ可能です。TestとLiveはデプロイを通じてコードを受け取り、コードは読み取り専用です。WordPressダッシュボードからのプラグインのインストールは、SFTP接続モードのDevでのみ機能します。WordPressがFTP認証情報を要求する場合は、環境または接続モードが間違っています。

#### Devへのインストール

1. PantheonのSite Dashboardで `Dev` タブを開き、`Code` を選択して、接続モードを `SFTP` に設定します。
2. `Site Admin` をクリックして、DevのWordPressダッシュボードを開きます。
3. `Plugins > Add New` に移動し、`FastComments` を検索して、`Install Now` をクリックします。
4. Site Dashboardに戻り、保留中の変更を確認し、コミットメッセージを入力して、`Commit` をクリックします。

このプラグインは [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) からも入手できます。Pantheonの `wordpress-composer-managed` アップストリームをベースにしたサイトでは、代わりにComposerを使用して、サイトの `composer.json` で設定されたWordPress.orgミラー(WPackagistまたはWP Packages)からプラグインを追加します。

#### TestとLiveへのデプロイ

1. `Test` タブを開き、`Deploys` を選択して、`Deploy Code from Development to Test Environment` をクリックします。
2. `Live` タブを開き、`Deploys` を選択して、`Deploy Code from Test to Live Environment` をクリックします。

プラグインの有効化状態はデータベースに保存され、各環境はそれぞれ独自のデータベースを持っています。FastCommentsを使用したい各環境で、その環境のWordPressダッシュボードの `Plugins` からプラグインを有効化してください。

Terminusを使用した同じ手順:

[inline-code-attrs-start title = 'Terminusでのインストールとデプロイ'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Liveでのセットアップの実行

LiveサイトのWordPress左ナビゲーションで `FastComments` をクリックし、セットアップ手順に従ってください。Liveデータベースにはサイトの現在のコメントが保存されているため、それらをFastCommentsにアップロードするには、そこでセットアップを実行します。セットアップについては [WordPressガイド](/guide-installation-wordpress.html) で説明されています。

#### ネットワーク要件

プラグインが行うすべてのリクエストは、Pantheonから `fastcomments.com` への、またはEUアカウントの場合は `eu.fastcomments.com` へのアウトバウンドHTTPSリクエストです。`/wp-json/fastcomments/v1/api/` 配下のプラグインのRESTルートは、プラグインの管理ページで使用され、管理者権限が必要です。