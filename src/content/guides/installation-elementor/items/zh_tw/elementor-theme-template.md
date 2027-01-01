本節適用於未指派至 Elementor 單篇文章範本的文章。文章內容可以在 WordPress 編輯器中撰寫，或使用 Elementor 建立。

主題的範本會輸出文章內容，其後接著留言區，而 FastComments 外掛程式會取代該留言區。無需在 Elementor 中進行任何變更。Elementor 的 Hello Elementor 主題會在文章與頁面的內容下方輸出留言範本。

#### 頁面版面配置

`Page Layout` 設定決定是否使用主題的範本。若要檢查此設定，請在 Elementor 編輯器中開啟該文章，並點擊頂部列中的頁面設定圖示。

- `Theme` 使用主題定義的版面配置，若主題有留言區，則包含留言區。
- `Default` 使用在 Elementor 網站設定中選擇的版面配置。
- `Elementor Canvas` 與 `Elementor Full Width` 僅輸出在 Elementor 中建立的內容，可選擇是否包含網站的頁首與頁尾。它們不會輸出留言區。

如果使用 `Elementor Canvas` 或 `Elementor Full Width` 的文章或頁面上缺少留言，請選擇 `Theme`，或使用 [HTML 小工具](#elementor-html-widget) 新增留言。