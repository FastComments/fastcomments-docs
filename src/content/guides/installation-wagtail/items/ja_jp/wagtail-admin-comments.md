Wagtailには、ページエディターにコメント機能が含まれています。編集者はこれを使ってページのフィールドにメモを残したり、管理画面内でお互いに返信したりできます。これらのコメントはサイトの訪問者には表示されず、FastCommentsとも関連していません。両者は同じサイト上で併用できます。

管理コメントはデフォルトで有効になっています。これはDjangoの設定で制御されます:

[inline-code-attrs-start title = 'Wagtail管理コメントを無効にする'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

この設定はFastCommentsウィジェットには影響しません。FastCommentsのコメントは、Wagtailの管理画面ではなく、[FastCommentsアカウント](https://fastcomments.com/auth/my-account)内でモデレートされます。