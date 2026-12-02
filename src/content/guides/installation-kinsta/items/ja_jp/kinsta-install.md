Kinstaのサイトでは、標準のWordPressプラグインインストーラーを使用します。MyKinstaでは、すでにインストールされているプラグインの更新、有効化、無効化は可能ですが、新しいプラグインはWordPressからインストールします。

#### WordPressからインストールする

1. サイトのWordPressダッシュボードにログインします。
2. `Plugins > Add New` に移動し、`FastComments` を検索します。
3. `Install Now` をクリックし、次に `Activate` をクリックします。

プラグインは [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) からダウンロードし、`Plugins > Add New > Upload Plugin` でアップロードすることもできます。

FastCommentsはKinstaの[禁止・非互換プラグインのリスト](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/)には含まれていないため、Kinstaはインストールをブロックしません。

#### セットアップの実行

WordPressの左側ナビゲーションで `FastComments` をクリックし、セットアップ手順に従います。セットアップでは、FastCommentsアカウントの作成または接続が行われ、アカウントがEUでホストされているかどうかの確認、既存のWordPressコメントのアップロードが可能です。手順の詳細は[WordPressガイド](/guide-installation-wordpress.html)を参照してください。

セットアップは、サイトの現在のコメントを保持している本番環境で実行してください。Kinstaのステージング環境でテストする前に、`Staging Environments and Domains` を参照してください。

#### ネットワーク要件

プラグインが行うすべてのリクエストは、Kinstaサーバーから `fastcomments.com` への、EUアカウントの場合は `eu.fastcomments.com` へのアウトバウンドHTTPSリクエストです。`/wp-json/fastcomments/v1/api/` 配下のプラグインのRESTルートは、プラグインの管理ページで使用され、管理者権限が必要です。インバウンドのファイアウォールルールやKinstaの設定変更は不要です。