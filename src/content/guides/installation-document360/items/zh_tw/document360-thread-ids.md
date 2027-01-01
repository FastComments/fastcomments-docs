程式碼將 `urlId`（用於識別留言串）設定為文章的路徑。例如，位於 `https://docs.example.com/docs/set-up-billing` 的文章，其 `urlId` 為 `/docs/set-up-billing`。查詢參數、URL hash 以及網域都不包含在這個值中。

- 變更文章的 slug 會改變其路徑，該文章隨後會顯示一個新的、空的留言串。Document360 中的重新導向規則無法搬移留言。僅變更標題不會改變 slug。
- 預設語言的文章，其 URL 可能同時包含語言代碼與不包含語言代碼兩種形式，例如 `/docs/en/set-up-billing` 和 `/docs/set-up-billing`。程式碼會從路徑中移除預設語言代碼，讓這兩個 URL 顯示相同的留言串。
- 其他語言的翻譯版本會在路徑中保留其語言代碼，因此每個翻譯版本都有自己獨立的留言串。

在留言已存在之後變更 `DEFAULT_LANGUAGE`，會改變部分文章的 `urlId`，這些文章隨後會顯示不同的留言串。

更多資訊請參閱 [urlId 文件](/guide-customizations-and-configuration.html#url-id)。