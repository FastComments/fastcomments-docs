#### プラットフォームドメイン

各Pantheon環境はプラットフォームドメイン上で提供されます:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastCommentsは、アカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に登録されたドメインでのみ読み込まれます。Liveサイトのカスタムドメインと、FastCommentsを有効にした状態でサイトを表示する各プラットフォームドメインを追加してください。

#### 環境間のコードとコンテンツ

コードはDevからTest、Liveへとデプロイによって反映されます。コンテンツは逆方向に移動します。各環境は独自のデータベースとファイルを持ち、TestとDevはLiveのデータベースのコピーでリフレッシュできます。そのため、FastCommentsのプラグインまたはモジュールは各環境で有効化する必要があり、その設定は環境ごとに保存されます。

TestまたはDevがLiveのデータベースのコピーを受け取ると、そのコピーにはLiveで保存されたFastCommentsの設定も含まれます。

#### DevとTest上のコメントスレッド

ページのコメントスレッドはドメインではなくコンテンツIDによって識別されます。WordPressプラグインは投稿IDを使用し、Drupalモジュールはフィールドがカスタム識別子を設定していない限り `drupal-<entity type>-<entity ID>` を使用します。DevまたはTestがLiveのデータベースのコピーを持ち、同じFastCommentsアカウントを使用している場合、DevまたはTest上の投稿はLiveと同じコメントスレッドを表示し、そこに投稿されたコメントはLiveにも表示されます。テストコメントはFastCommentsのモデレーションダッシュボードで削除してください。

WordPressでは、コピーされたデータベースにはプラグインをFastCommentsに接続するトークンも含まれるため、DevまたはTestサイトは同じアカウントで独自のコメント同期を実行します。テスト中でない場合は、DevとTestでプラグインを無効化してください。無効化すると、その環境のデータベースからトークンが削除され、そこの同期が停止します。Liveには影響しません。

#### スリープ状態の環境

Pantheon Cronは、アイドル状態でスピンダウンした環境では実行されません。WordPressでは、プラグインの同期はスピンダウンしている環境では実行されません。ウィジェットはcronに依存しません。