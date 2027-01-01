#### 更新

プラグインの更新は、リポジトリ内のプラグインディレクトリを置き換えることで行います。新しいブランチで:

[inline-code-attrs-start title = 'FastComments プラグインの更新'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

初回インストール時と同様に、ブランチをプッシュしてプルリクエストを作成します。プラグインはデプロイ後の最初の WordPress リクエストで新しいバージョンを検出し、必要に応じてデータベーステーブルを更新します。FastComments との接続およびプラグインの設定は保持されます。

VIP Dashboard の `Plugins` パネルには、デプロイ済みプラグインの利用可能な更新が一覧表示されます([Codebase Manager](https://docs.wpvip.com/codebase-manager/))。

#### 削除

プラグインを非アクティブ化すると、WordPress データベースから接続トークンが削除され、同期イベントのスケジュールが解除されます。このコードは、`Plugins` 画面でプラグインが非アクティブ化されたときにのみ実行されます。`plugin-loader.php` から行を削除してもこのコードは実行されず、トークンとスケジュールされたイベントはデータベースに残ります。

コードでアクティブ化されたプラグインを削除するには:

1. `/client-mu-plugins/plugin-loader.php` から `wpcom_vip_load_plugin()` の行を削除してデプロイします。`plugins/fastcomments` ディレクトリは保持してください。
2. `Plugins` 画面で、プラグインが非アクティブの場合は FastComments の下の `Activate` をクリックし、その後 `Deactivate` をクリックします。
3. リポジトリから `plugins/fastcomments` ディレクトリを削除してデプロイします。

WordPress に同期されたコメントは WordPress データベースに残り、テーマのコメントセクションが再び表示されます。FastComments アカウント内のコメントは削除されません。プラグインを削除する前に最近のコメントを WordPress にコピーしたい場合は、先に `Manually Sync` を実行してください。