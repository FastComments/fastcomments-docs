許多 Hexo 主題都包含第三方留言系統的設定。如果您的佈景主題已經會顯示留言區，請在主題設定中將其停用，以免文章同時出現兩個留言區。

預設主題 `landscape` 在設定了 `disqus_shortname` 時，或在 `valine.enable` 為 `true` 且設定了 Valine 的 `appId` 與 `appKey` 時，會在文章上顯示留言區。若要停用這些功能，請在主題設定中移除 `disqus_shortname` 的值，並將 `valine.enable` 設為 `false`（位於網站根目錄的 `_config.landscape.yml`，或主題本身的 `_config.yml`）。

至於其他主題，請參閱該主題的文件以了解其留言設定的名稱。