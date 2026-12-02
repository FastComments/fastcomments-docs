WordPressの管理画面で `Plugins > Add Plugin` に移動し、`FastComments` を検索して、`Install Now` をクリックし、その後 `Activate` をクリックします。プラグインは [wordpress.org](https://wordpress.org/plugins/fastcomments/) からダウンロードし、`Plugins > Add Plugin > Upload Plugin` でアップロードすることもできます。

有効化した後、管理メニューの `FastComments` をクリックします。セットアップでは、アカウントがEUにあるかどうかを尋ねられ、サイトをFastCommentsアカウントに接続し、サイトの既存のWordPressコメントをアップロードできます。アップロードが完了するまで、セットアップページを開いたままにしてください。各セットアップ手順、およびモデレーション、通知、SSOについては、[WordPressガイド](/guide-installation-wordpress.html)で説明されています。

#### Pagelyプラグインポリシー

FastCommentsは、Pagelyの[許可されていないプラグインのリスト](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed)には含まれていません。

Pagelyは[WordPressプラグインを自動的に更新する](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates)ため、FastCommentsプラグインの新しいリリースは手動更新なしでインストールされます。

#### ネットワーク要件

プラグインとFastComments間のすべての通信は、WordPressサーバーから `fastcomments.com`(EUアカウントの場合は `eu.fastcomments.com`)へのアウトバウンドHTTPSです。コメントはWordPressサーバーがFastCommentsをポーリングすることでWordPressに同期されるため、FastCommentsがサイトへのインバウンド接続を開くことはありません。Pagelyでは、[外部システムからのインバウンド接続](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM)に対してのみ、サポートチケットとWAFへのIP許可リストの登録が必要となるため、FastCommentsのためにPagelyサポートへの依頼は不要です。