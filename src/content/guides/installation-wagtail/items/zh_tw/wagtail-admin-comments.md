Wagtail 在頁面編輯器中包含留言功能。編輯者可以使用它在管理後台對頁面的欄位留下備註並互相回覆。這些留言不會顯示給網站訪客，且與 FastComments 無關。兩者可以在同一個網站上同時使用。

管理後台留言預設為啟用。它們由一個 Django 設定控制：

[inline-code-attrs-start title = '關閉 Wagtail 管理後台留言'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

此設定對 FastComments 小工具沒有影響。FastComments 留言是在您的 [FastComments 帳戶](https://fastcomments.com/auth/my-account)中審核，而不是在 Wagtail 管理後台中。