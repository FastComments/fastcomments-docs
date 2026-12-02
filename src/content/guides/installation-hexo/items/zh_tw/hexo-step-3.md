腳本會在 Hexo 啟動時載入。如果 `hexo server` 已經在執行中，請先停止它並重新啟動，以便載入 `scripts/fastcomments.js`：

[inline-code-attrs-start title = '啟動本機伺服器'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

開啟 `http://localhost:4000/` 上的一篇文章，檢查留言小工具是否顯示在文章內容下方。

當小工具如預期顯示時，使用您平常的工作流程產生並部署網站，例如：

[inline-code-attrs-start title = '產生並部署'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` 會移除快取檔案以及先前產生的檔案，因此所有文章都會使用新腳本重新產生。