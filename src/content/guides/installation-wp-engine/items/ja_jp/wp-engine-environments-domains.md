FastCommentsウィジェットは、アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に登録されているドメインでのみ読み込まれます。サイトが開かれるすべてのドメインを追加してください。

#### 環境ドメイン

WP Engineのサイトには、本番(Production)、ステージング(Staging)、開発(Development)の環境があります。各環境には `environmentname.wpenginepowered.com` 形式のデフォルトドメインがあります([サイトと環境の管理](https://wpengine.com/support/environments/))。ドメイン設定ページに以下を追加してください:

- 本番環境のカスタムドメイン(`example.com` や `www.example.com` など)。
- プラグインが有効になっている各ステージング環境または開発環境の `environmentname.wpenginepowered.com` ドメイン。
- カスタムドメインを割り当てる前にそのドメインでサイトが開かれる場合の、本番環境の `environmentname.wpenginepowered.com` ドメイン。

#### 環境のコピー

ユーザーポータルで `Push to` または `Pull from` を使って作成したコピーには、`Full` を選択した場合、またはデータベーステーブルを選択して `Custom` を選択した場合にデータベースが含まれます([環境のコピー](https://wpengine.com/support/copy-site/))。データベースには、FastCommentsプラグインの設定と、プラグインをFastCommentsアカウントに接続するトークンが含まれています。本番環境からコピーされたステージング環境は、プラグインが各スレッドをWordPressの投稿IDで識別するため、本番環境と同じコメントスレッドを読み込みます。

バージョン3.20.0以降、プラグインはサイトが接続時とは異なるアドレスで実行されていることを検出します。その環境ではコメントとユーザーの同期を停止し、WordPress管理画面に3つの選択肢を含む通知を表示します:

- `This is a copy`: この環境では同期はオフのままになり、コメントは読み取り専用になります。ステージング環境や開発環境にはこれを使用してください。
- `The site moved`: 接続がこのアドレスに移り、ここで同期が再開されます。旧アドレスのサイトは同期を停止します。
- `This is a new site`: サイトはFastCommentsから切断され、セットアップがやり直されます。WordPress内のコメントは保持されます。

管理者が選択するまで、コピーへの訪問者は引き続きコメントを投稿でき、それらのコメントは本番サイトに表示されます。例外として、WordPressが `production` 以外の環境タイプを報告する環境では、選択が行われる前にコメントは読み取り専用になります。本番環境を初めて環境にコピーした後は、`This is a copy` を選択してください。

プラグインが接続された後に、本番環境のWordPressアドレスを `environmentname.wpenginepowered.com` ドメインからカスタムドメインに変更することも、アドレスの変更に該当します。その間も本番環境ではコメントは引き続き機能します。同期を再開するには `The site moved` を選択してください。

アドレスに関係なく環境を一時停止したままにするには、その環境の `wp-config.php` に `define('FASTCOMMENTS_SAFE_MODE', true);` を追加してください。この行を削除するまで、同期はオフのままになり、コメントは読み取り専用になります。

キャッシュ除外などのWP Engineの設定は環境間でコピーされません。各環境で `Alternate cron` のトグルを個別に確認してください。