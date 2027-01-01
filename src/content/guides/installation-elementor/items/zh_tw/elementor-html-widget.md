Elementor 的 HTML 小工具支援 HTML、CSS 和 JavaScript,並包含在免費的 Elementor 外掛中([HTML widget](https://elementor.com/help/html-widget/))。您可以使用它在個別頁面(例如登陸頁面)上新增留言,而無需使用 FastComments 外掛。

預設情況下,只有管理員可以使用 HTML 小工具。這可以在 Elementor 的角色管理員(Role Manager)中更改。

1. 在 Elementor 編輯器中開啟該頁面。
2. 將 `HTML` 小工具從小工具面板拖曳到留言應出現的位置。
3. 將以下程式碼貼到 `HTML Code` 欄位中:

[code-example-start config = {}; title = 'FastComments Elementor 程式碼'; code-example-end]

發佈該頁面,如果已經發佈則進行更新。

如果您已登入 FastComments,上述程式碼片段會包含您的租戶 ID。如果程式碼片段中的租戶 ID 是 `demo`,請登入並重新載入此頁面,或將 `demo` 替換為[您的租戶 ID](https://fastcomments.com/auth/my-account/get-acct-code)。

#### 留言討論串

程式碼片段透過頁面 URL 來識別留言討論串,因此相同的程式碼可以貼到多個頁面,而每個頁面都有自己獨立的討論串。若要在 URL 變更時保留討論串,請在設定中設定 [URL ID](/guide-customizations-and-configuration.html#url-id),並在每個頁面上使用不同的值。

#### 每個頁面僅使用一種方法

HTML 小工具不會移除 WordPress 留言區。如果頁面同時顯示 WordPress 留言區,請在頁面設定中關閉 `Allow Comments`。

請勿將程式碼片段新增到透過 FastComments 外掛顯示留言的文章中。外掛透過 WordPress 文章 ID 識別討論串,而程式碼片段則透過頁面 URL 識別,因此兩者會顯示不同的討論串。外掛的排程同步不會將透過程式碼片段發佈的留言複製到 WordPress 資料庫中。