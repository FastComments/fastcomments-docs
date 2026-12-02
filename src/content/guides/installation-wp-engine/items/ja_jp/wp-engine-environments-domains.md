FastCommentsウィジェットは、アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に登録されているドメインでのみ読み込まれます。サイトが開かれるすべてのドメインを追加してください。

#### 環境ドメイン

WP Engineのサイトには、本番環境、ステージング環境、開発環境があります。各環境には `environmentname.wpenginepowered.com` 形式のデフォルトドメインがあります([Manage Sites and Environments](https://wpengine.com/support/environments/))。ドメイン設定ページに以下を追加してください:

- 本番環境のカスタムドメイン(`example.com` や `www.example.com` など)。
- プラグインが有効になっている各ステージング環境または開発環境の `environmentname.wpenginepowered.com` ドメイン。
- カスタムドメインが設定される前にそのドメインでサイトが開かれる場合の、本番環境の `environmentname.wpenginepowered.com` ドメイン。

#### 環境のコピー

User Portalで `Push to` または `Pull from` を使用して作成したコピーは、`Full` を選択した場合、またはデータベーステーブルを選択して `Custom` を選択した場合にデータベースを含みます([Copy an Environment](https://wpengine.com/support/copy-site/))。データベースにはFastCommentsプラグインの設定が含まれているため、本番環境からコピーされたステージング環境は同じFastCommentsアカウントを使用し、プラグインが各スレッドをWordPressの投稿IDで識別するため、本番環境と同じコメントスレッドを読み込みます。ステージング環境で投稿されたコメントは本番サイトに表示されます。テスト後は、FastCommentsのモデレーションページからテストコメントを削除してください。

コピーされたデータベースには、プラグインをFastCommentsに接続するトークンも含まれているため、コピー先は同じアカウントで独自のコメント同期を実行します。テストを行っていない場合は、ステージング環境および開発環境でプラグインを無効化してください。無効化すると、その環境のデータベースからトークンが削除され、その環境での同期が停止します。本番サイトには影響しません。

キャッシュ除外などのWP Engineの設定は環境間でコピーされません。各環境で個別に `Alternate cron` のトグルを確認してください。