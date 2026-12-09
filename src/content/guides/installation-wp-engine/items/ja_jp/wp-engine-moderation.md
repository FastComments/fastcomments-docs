コメントのモデレーションは、WordPress管理画面の `Comments` 画面ではなく、FastCommentsの [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) ページで行われます。WordPress管理画面のFastCommentsプラグインページからリンクされています。詳細なリファレンスは [モデレーションガイド](/guide-moderation.html) をご覧ください。

#### レビュー量の選択

レビューが必要なコメントの数は、[Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) ページの承認設定によって異なります:

- `Automatically Approve Comments` は、スパムと検出されない限り、コメントを投稿された時点で表示します。この設定がオフの場合、すべてのコメントはモデレーターが承認するまで非表示になります。
- `Only Auto Approve For Approved Users` は、コメント投稿者の最初のコメントのみ承認を必要とします。コメントが一度承認されると、それ以降のコメントはレビューなしで表示されます。
- `Only Auto Approve Verified Comments` は、メールアドレスが未確認のコメント投稿者からのコメントのみ承認を必要とします。
- `Automatically Un-Approve Flagged Comments` は、設定した数の読者によってフラグが立てられたコメントを非表示にします。これにより、モデレーターが見る前に読者がコメントを削除できるようになります。

これらの設定については、[承認の仕組み](/guide-moderation.html#moderation-approvals) と [フラグ機能](/guide-moderation.html#flagging) で説明されています。

#### キューの処理

- 一括操作では、選択したすべてのコメントを承認、削除、スパムとしてマーク、またはレビュー済みとしてマークできます。`Select All` は、現在のページのコメントだけでなく、現在のフィルターに一致するすべてのコメントに拡張できます。[一括操作](/guide-moderation.html#bulk-actions) を参照してください。
- コメント投稿者は、そのコメントから、メールアドレスまたはIPアドレスによって、永久に、またはシャドウバンで禁止できます。[ユーザーの禁止](/guide-moderation.html#banning-users) を参照してください。
- モデレーションページには、[キーボードショートカット](/guide-moderation.html#keyboard-shortcuts)、[フィルター](/guide-moderation.html#filters)、および [検索](/guide-moderation.html#search) があります。
- 不適切な言葉は、編集可能な単語ブラックリストを使用して自動的にマスクされます。[不適切な言葉のマスキング](/guide-moderation.html#profanity-mask) を参照してください。

モデレーション操作は、ページを開いている訪問者に即座に適用されます。コメントはキャッシュされたHTMLの一部ではないため、WP Engineのキャッシュをクリアする必要はありません。

#### メールによるモデレーション

管理者とモデレーターは、毎日、毎週、または毎月のダイジェストメールを受け取ることができます。ダイジェストには、レビューが必要な最新の3件のコメントが表示されます。それぞれに、ログインせずに承認、スパムとしてマーク、または返信用に開くためのリンクがあります。頻度は [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications) ページで設定します。[メールによるモデレーション](/guide-moderation.html#moderation-via-email) を参照してください。

これらのメールはFastCommentsによって送信され、WordPressサイトのメール設定は使用されません。

#### 投稿ページからのモデレーション

ログインしたモデレーターは、投稿自体のコメントスレッドからコメントを操作できます: ピン留め、編集、削除、削除してコメント投稿者を禁止、承認または非表示、スパムまたは非スパムとしてマーク。コメントエリア上部のメニューにある `Close Thread` は、その投稿への新しいコメントを停止します。[コメントウィジェットからのモデレーション操作](/guide-moderation.html#comment-actions-from-comment-widget) を参照してください。

WordPressエディターで `Allow comments` がオフになっている投稿では、既存のコメントが読み取り専用で表示されます。

#### 作業の分担

- モデレーターは、[Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) ページで名前とメールアドレスを指定して追加できます。WP EngineサイトのWordPressアカウントは必要ありません。[モデレーターの追加](/guide-moderation.html#moderators-adding) を参照してください。
- プラグインのSSOオプションが有効になっている場合、WordPressユーザーはWordPressアカウントでコメントウィジェットにログインします。WordPressの管理者を [Users & Administrators](https://fastcomments.com/auth/my-account/users) に、モデレーターをComment Moderatorsに、同じメールアドレスで追加してください。
- モデレーターページには、各モデレーターについて、承認、レビュー、削除、編集、スパムとしてマークしたコメントの数、および禁止したユーザーの数が表示されます。[モデレーター統計](/guide-moderation.html#moderator-stats) を参照してください。
- [モデレーショングループ](/guide-moderation.html#moderation-groups) は、モデレーターが表示できるコメントを制限します。

#### 自動化されたモデレーションと管理されたモデレーション

[AIエージェント](/guide-ai-agents.html) は、新しいコメントやフラグのしきい値などのイベントに応答し、スパムのマーク、ユーザーの禁止、返信の作成ができます。各エージェントはドライランモードで開始され、実際に操作を実行することなく、実行予定の操作を記録します。

[Human Moderation Services](/guide-moderation.html#human-moderation-services) は、FastCommentsのモデレーターがお客様のガイドラインに従ってキューをモデレーションするサービスです。