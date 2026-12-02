WordPressの管理画面で `Plugins > Add Plugin` に移動し、`FastComments` を検索して、`Install Now` をクリックし、その後 `Activate` をクリックします。プラグインは [wordpress.org](https://wordpress.org/plugins/fastcomments/) からダウンロードし、`Plugins > Add Plugin > Upload Plugin` でアップロードすることもできます。

有効化した後、管理メニューの `FastComments` をクリックします。セットアップでは、アカウントがEU内にあるかどうかの確認、サイトとFastCommentsアカウントの接続、およびサイトの既存のWordPressコメントのアップロードが行われます。アップロードが完了するまで、セットアップページを開いたままにしてください。各セットアップ手順、およびモデレーション、通知、SSOについては、[WordPressガイド](/guide-installation-wordpress.html)で説明されています。

#### WP Engineのプラグインポリシー

FastCommentsは、WP Engineの[禁止プラグインのリスト](https://wpengine.com/support/disallowed-plugins/)には含まれていません。WP Engineは、このリストが禁止プラグインに関する唯一の信頼できる情報源であると述べています。

#### ネットワーク要件

プラグインとFastComments間のすべての通信は、WordPressサーバーから `fastcomments.com`(EUアカウントの場合は `eu.fastcomments.com`)へのアウトバウンドHTTPSです。コメントは、WordPressサーバーがFastCommentsをポーリングすることでWordPressに同期されるため、FastCommentsがサイトへのインバウンド接続を開くことはありません。

プラグインのセットアップページは、サイト上の `/wp-json/fastcomments/v1/api/` 配下の管理者専用REST APIルートを呼び出します。これは `/index.php?rest_route=/fastcomments/v1/api/...` としてリクエストされます。これらのルートは、ログイン済みの管理者からのリクエストのみを受け付けます。