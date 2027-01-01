WordPress VIPアプリケーションには、1つの本番環境があり、非本番環境を持つことができます。新しい環境ごとに、`go-vip.net` または `go-vip.co` のサブドメインである利便ドメインが割り当てられます。非本番環境は利便ドメインをそのまま使うことも、カスタムドメインを使うこともできます。本番環境を公開するには、カスタムドメインが必要です([利便ドメイン](https://docs.wpvip.com/domains/convenience-domains/))。

#### データ同期

データ同期は、ある環境のデータベース全体を別の環境にコピーし、コピー元環境のドメインをコピー先のドメインに置き換えます([環境間のデータ同期](https://docs.wpvip.com/databases/data-sync-between-environments/))。データベースには、FastCommentsプラグインの設定と、プラグインをFastCommentsアカウントに接続するトークンが含まれています。本番環境から同期された環境は、プラグインが各スレッドをWordPressの投稿IDで識別するため、本番環境と同じコメントスレッドを読み込みます。

バージョン3.20.0以降、プラグインはサイトが接続時とは異なるアドレスで動作していることを検出します。この検出はドメイン置き換えの影響を受けません。プラグインはその環境でのコメントとユーザーの同期を停止し、WordPress管理画面に3つの選択肢を含む通知を表示します:

- `This is a copy`: 同期はオフのままとなり、この環境ではコメントは読み取り専用になります。非本番環境ではこれを選択してください。
- `The site moved`: 接続がこのアドレスに移行し、ここで同期が再開されます。旧アドレスのサイトは同期を停止します。
- `This is a new site`: サイトはFastCommentsから切断され、セットアップがやり直されます。WordPress内のコメントは保持されます。

選択が行われるまで、非本番環境ではコメントは読み取り専用です。そこでは `wp_get_environment_type()` が `development`、`staging`、または `local` を返し、プラグインは `production` 以外のすべての環境タイプにおいて、アドレスが変更された場合にコメントを読み取り専用にします。

選択内容は環境のデータベースに保存されます。本番環境からの次回のデータ同期で上書きされ、通知が再度表示されます。

#### 非本番環境を読み取り専用に保つ

各データ同期の後に選択を行わずに、すべての非本番環境でFastCommentsを一時停止するには、`/vip-config/vip-config.php` で `FASTCOMMENTS_SAFE_MODE` を定義します:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

この定数を `true` に設定すると、同期はオフになり、既存のコメントは読み取り専用として表示され、通知は不要になります。定数が `true` の環境では、FastCommentsのセットアップを完了できません。

#### 非本番環境でのコメント投稿のテスト

コメント投稿をテストするには、その環境で `FASTCOMMENTS_SAFE_MODE` を未定義のままにします。データベースが接続済みの本番環境からコピーされたものである場合は、`This is a new site` を選択してください。その後、セットアップを実行し、テストコメントが本番のコメントスレッドに追加されないよう、環境を別のFastCommentsアカウントに接続します。

#### サイトの公開

VIPダッシュボードでカスタムドメインをプライマリドメインとして設定すると、データベース内の利便ドメインが置き換えられます。本番環境が利便ドメインを使用している間にプラグインを接続していた場合、これはアドレスの変更に該当します。訪問者は引き続き本番環境でコメントを投稿できますが、同期は一時停止されます。再開するには、WordPress管理画面で `The site moved` を選択してください。