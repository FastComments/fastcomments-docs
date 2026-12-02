在主題程式碼中，找到 `<data:post.body/>` 標籤。Blogger 會用每篇文章的內容替換此標籤。將以下程式碼直接貼在其後：

[inline-code-attrs-start title = 'Blogger FastComments 程式碼'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

當你登入 FastComments 後，此程式碼片段會包含你的租戶 ID 而非 `demo`。如果它仍然顯示 `tenantId: 'demo'`，請登入並重新載入此頁面，或將 `demo` 替換為你的租戶 ID。

點擊 `Save` 以儲存主題。

此程式碼的運作方式如下：

- `<b:if cond='data:blog.pageType == "item"'>` 將小工具限制在單篇文章頁面。Blogger 對文章頁面回報的頁面類型為 `item`，首頁為 `index`，封存頁面為 `archive`，因此小工具不會在列出多篇文章的頁面上呈現。
- `expr:` 屬性會將文章 ID、永久連結和標題寫入容器元素。`data:post.id` 是文章的數字 ID，並被用作 `urlId`，因此即使文章的永久連結變更，留言串仍會與該文章保持關聯。`data:post.url` 會被儲存為通知與審核工具中指向該文章的連結。
- Blogger 主題是 XML 文件。`//<![CDATA[` 和 `//]]>` 這幾行將腳本標記為字元資料，使主題解析器不會將其當作標記語法來讀取。

如果主題中包含多個 `<data:post.body/>`，只需在其中一個之後加入程式碼。小工具會呈現到頁面上第一個 id 為 `fastcomments-widget` 的元素中。

開啟任何已發佈的文章，確認留言小工具出現在文章內容下方。