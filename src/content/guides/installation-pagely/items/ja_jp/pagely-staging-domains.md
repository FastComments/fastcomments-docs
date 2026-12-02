FastCommentsウィジェットは、アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に登録されているドメインでのみ読み込まれます。本番環境、ステージング環境、プレビュー環境のホスト名を含め、サイトが開かれるすべてのドメインを追加してください。

#### プレビューURL

プライマリドメインを持たないアプリは、プレビューモードで `*.pressdns.com` のサブドメインで提供され、プレビューURLではすべてのキャッシュが無効になります([プレビューモードについて](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode))。プレビューURLでFastCommentsをテストするには、そのホスト名をドメイン設定ページに追加してください。

#### ステージングサイト

Pagelyのステージングサイトは、独自のプライマリドメインを持つ別のアプリであり、通常は `staging.example.com` のようなサブドメインです([ステージング環境の作成](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment))。ステージングドメインをドメイン設定ページに追加してください。

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync)はファイルとデータベースの両方をコピーするため、本番環境からクローンされたステージングサイトはFastCommentsプラグインの設定を保持します。プラグインはWordPressの投稿IDによって各スレッドを識別するため、ステージングサイトは同じFastCommentsアカウントを使用し、本番環境と同じコメントスレッドを読み込みます。ステージング環境に投稿されたコメントは本番サイトにも表示されます。テスト後は、FastCommentsのモデレーションページからテストコメントを削除してください。

コピーされたデータベースには、プラグインをFastCommentsに接続するトークンも含まれているため、ステージングサイトは同じアカウントで独自のコメント同期を実行します。テストしていない場合は、ステージング環境でプラグインを無効化してください。無効化すると、トークンがステージングのデータベースから削除され、そちらでの同期が停止します。本番サイトには影響しません。

#### ドメインエイリアス

Atomicのアプリの `Domains` タブで追加した追加ドメイン([Atomicでのドメインエイリアスの追加](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic))でサイトが応答する場合、たとえば `www.example.com` のような場合、各エイリアスもドメイン設定ページに追加してください。