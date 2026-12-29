Smart Snippet 適用於透過其 JS 嵌入方式加入 DropInBlog 的網站，即 DropInBlog 中 `Code & Layout` 的 `Blog Script` 與 `Blog Container`。這是建議的做法，因為 DropInBlog 會將留言區直接放置在文章內容之後。

使用 JS 嵌入的網站也可以改為將 FastComments 程式碼加入自己的頁面，放在 DropInBlog 程式碼旁邊。當留言區需要放置在部落格容器之外時，例如頁面版面中 DropInBlog 不會渲染的部分，請使用此方法。請勿同時使用兩種方法，否則留言區會被加入兩次。

DropInBlog 會在同一個頁面上顯示文章列表與每篇文章，並透過在網址後加上 `?p=` 與文章的 slug 來開啟文章。以下程式碼只會在網址包含 `?p=` 時載入留言區，因此文章列表與分類頁面不會顯示留言區。如果部落格使用 DropInBlog 的 SEO Supercharger 產生乾淨的文章網址，網址就不會包含 `?p=`,此時請改用 Smart Snippet。

將程式碼貼到部落格頁面的 HTML 中，直接放在 `Blog Container` 之後：

[inline-code-attrs-start title = 'DropInBlog JS Embed With FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

第一行是頁面上已有的 `Blog Container`。請將 DropInBlog 的 `Blog Script` 保留在原處。

使用此方法時，留言區會出現在 DropInBlog 為文章渲染的所有內容之下，包括 `Back to Blog` 連結與相關文章。若要讓它直接顯示在文章內容之後，請使用 Smart Snippet。