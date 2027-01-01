Podpage 的視覺化編輯器在頁面儲存時可能會改寫手寫的 HTML。Podpage 將 `<>` 原始碼檢視描述為適合嵌入內容與小型程式碼片段，並為 HTML 必須保持原樣的頁面提供程式碼編輯器。

如果小工具在頁面編輯後不再顯示，可能是視覺化編輯器更改了 FastComments 程式碼。為避免這種情況，請將頁面切換至程式碼編輯器：

1. 在 Podpage 儀表板中，前往 `Pages`，開啟自訂頁面，然後點擊 `Edit Page`。
2. 點擊編輯器頂部的 `Switch to the code editor`。Podpage 會儲存頁面並在程式碼編輯器中重新開啟。
3. 檢查 FastComments 程式碼是否完整，若不完整請重新貼上。
4. 點擊 `Save`。

切換回視覺化編輯器可能會在頁面第一次儲存時改寫或移除頁面 HTML 的部分內容。

#### Canvas 頁面

將 `Page Style` 設定為 `Canvas` 的自訂頁面沒有內容欄位，因此小工具會填滿頁面的整個寬度。Podpage 頁面會載入 Bootstrap 4，因此可以將 FastComments 程式碼放在具有 `container` class 的元素內，讓小工具具有標準的內容寬度：

[inline-code-attrs-start title = 'Canvas 頁面的容器'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- 在此貼上 FastComments 程式碼 -->
</div>
[inline-code-end]