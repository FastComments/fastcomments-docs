WordPress VIPでは、プラグインをWordPress管理画面からインストール、更新、削除することはできません。プラグインは、アプリケーションのwpcomvip GitHubリポジトリの`/plugins`ディレクトリにファイルをコミットすることで追加します([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/))。WordPress VIPでは、プラグインごとに個別のプルリクエストが求められます。

各環境はリポジトリの1つのブランチからデプロイされます。ブランチは、選択した環境についてVIP Dashboardの`Code > Repository Management`に表示されます。以下のコマンドでは、`<repository>`をリポジトリ名に、`<non-production-branch>`を非本番環境にデプロイするブランチに置き換えてください:

[inline-code-attrs-start title = 'FastCommentsプラグインの追加'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

アーカイブは[wordpress.org](https://wordpress.org/plugins/fastcomments/)の現在のリリースです。展開すると`plugins/fastcomments`になり、プラグインのメインファイルは`plugins/fastcomments/fastcomments-wordpress-plugin.php`です。

`add/fastcomments`から非本番ブランチへのプルリクエストを作成してください。マージすると、その環境にコードがデプロイされます。テスト後、`add/fastcomments`から本番環境にデプロイするブランチへの2つ目のプルリクエストを作成します。

これらの手順は、Default Deploymentを使用する環境に適用されます。Custom Deploymentを使用する環境は、別のリポジトリからコードをデプロイします。その場合は、そちらの`/plugins`ディレクトリにプラグインを追加してください。

#### ファイルシステム

WordPress VIPのアプリケーションコンテナは読み取り専用であり、ローカルファイルシステムにファイルを書き込むプラグインは変更を加えないと動作しません([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/))。FastCommentsプラグインはファイルを書き込みません。設定はWordPressオプションとして保存し、同期状態はサイトのテーブルプレフィックスが付いた2つのデータベーステーブル`fastcomments_comment_ids`と`fastcomments_event_ids`に保存します。

#### 送信リクエスト

プラグインとFastComments間のすべての通信は、WordPress HTTP APIを経由して、WordPressサーバーから`fastcomments.com`(EUアカウントの場合は`eu.fastcomments.com`)への送信HTTPSです。FastCommentsがサイトへの受信接続を開くことはありません。

プラグインは、セットアップ中、同期の実行中、管理者がプラグインの同期およびSSO設定を使用する際、またSSOが有効な場合はWordPressユーザーの作成時または変更時に、これらのリクエストを送信します。投稿のレンダリング中にFastCommentsへリクエストを送信することはありません。コメントは訪問者のブラウザが読み込みます。