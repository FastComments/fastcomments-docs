FastCommentsウィジェットは、アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に登録されているドメインでのみ読み込まれます。本番環境、ステージング環境、プレビュー環境など、サイトが開かれるすべてのドメインを追加してください。

#### プレビューURL

プライマリドメインを持たないアプリは、プレビューモードで `*.pressdns.com` のサブドメインで提供され、プレビューURLではすべてのキャッシュが無効になります([プレビューモードについて](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode))。プレビューURLでFastCommentsをテストするには、そのホスト名をドメイン設定ページに追加してください。

#### ステージングサイト

Pagelyのステージングサイトは、独自のプライマリドメインを持つ別のアプリであり、通常は `staging.example.com` のようなサブドメインです([ステージング環境の作成](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment))。ステージングドメインをドメイン設定ページに追加してください。

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync)はファイルとデータベースの両方をコピーするため、本番環境からクローンされたステージングサイトは、FastCommentsプラグインの設定と、プラグインをFastCommentsアカウントに接続するトークンを保持します。プラグインはWordPressの投稿IDによって各スレッドを識別するため、ステージングサイトは本番環境と同じコメントスレッドを読み込みます。

バージョン3.20.0以降、プラグインはサイトが接続時とは異なるアドレスで実行されていることを検出します。そのサイトでのコメントとユーザーの同期を停止し、WordPress管理画面に3つの選択肢を含む通知を表示します:

- `This is a copy`: 同期はオフのままとなり、このサイトではコメントは読み取り専用になります。ステージングサイトにはこれを使用してください。
- `The site moved`: 接続がこのアドレスに移動し、ここで同期が再開されます。旧アドレスのサイトは同期を停止します。
- `This is a new site`: サイトはFastCommentsから切断され、セットアップが最初からやり直されます。WordPress内のコメントは保持されます。

管理者が選択するまでの間、ステージングサイトの訪問者は引き続きコメントを投稿でき、それらのコメントは本番サイトに表示されます。例外として、WordPressが `production` 以外の環境タイプを報告するサイトでは、選択が行われる前にコメントは読み取り専用になります。新しいステージングアドレスへのクローンを作成するたびに、`This is a copy` を選択してください。

アドレスに関係なくサイトを一時停止したままにするには、`wp-config.php` に `define('FASTCOMMENTS_SAFE_MODE', true);` を追加してください。この行を削除するまで、同期はオフのままとなり、コメントは読み取り専用になります。

#### ドメインエイリアス

Atomicのアプリの `Domains` タブで追加した追加ドメインでサイトが応答する場合([Atomicでのドメインエイリアスの追加](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic))、`www.example.com` など、各エイリアスもドメイン設定ページに追加してください。