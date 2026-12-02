放置在 Duda 網站頁首或頁尾的 HTML 小工具會出現在網站的所有頁面上。

在 Duda 編輯器中開啟網站。在側邊面板中,點擊 `Add`,然後點擊 `Elements`。搜尋 `HTML`,然後將 HTML 小工具拖曳到網站頁尾的某一列或欄中。

右鍵點擊該小工具並選擇 `Edit Content`。在 flex 模式或 Editor 2.0 中,從小工具的浮動選單開啟內容編輯器。將以下程式碼貼到內容編輯器中:

[code-example-start config = {}; title = 'FastComments Duda 全頁面程式碼'; code-example-end]

發佈網站。每個頁面都有自己獨立的留言串,因為該小工具會根據頁面 URL 來識別留言串。

該小工具也會出現在不希望顯示留言的頁面上,例如聯絡我們頁面。若只想在特定頁面顯示留言,請改用[特定頁面](#duda-page-step-1)方法。