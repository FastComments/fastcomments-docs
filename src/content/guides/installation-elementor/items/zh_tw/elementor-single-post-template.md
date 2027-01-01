在 Elementor 的 Theme Builder 中建立的單篇文章（Single Post）範本，會取代其適用文章的主題範本。主題的留言區並非 Elementor 範本的一部分，因此範本需要 Elementor 的 Post Comments 小工具。Theme Builder 與 Post Comments 小工具需要 Elementor Pro。

#### 新增 Post Comments 小工具

1. 在 WordPress 管理後台，前往 `Elementor > Theme Builder`。
2. 選擇單篇文章範本並點擊 `Edit`。若要建立範本，請點擊 `Single Post` 旁的加號。
3. 將 `Post Comments` 小工具從小工具面板拖曳到留言應出現的位置，例如 `Post Content` 小工具下方。
4. 在小工具的 `Content` 分頁中，將 `Skin` 保持為 `Theme Comments`，並將 `Source` 設為 `Current Post`。
5. 點擊 `Publish`。若是新範本，請新增一個顯示條件以選取其適用的文章，然後點擊 `Save & Close`。

`Theme Comments` 是該小工具唯一的外觀樣式。它會輸出 WordPress 的留言範本，而 FastComments 外掛會將其替換為 FastComments 留言小工具。當 `Source` 設為 `Current Post` 時，每篇文章會顯示自己的留言串。當 `Source` 設為 `Custom` 時，所有使用該範本的文章都會顯示你所選取的那一篇文章的留言串。

開啟一篇已發佈的文章以檢查結果。每個範本只新增一個 Post Comments 小工具，因為外掛在每個頁面只顯示一個留言小工具。

#### 若範本未被套用

單篇文章範本僅適用於其頁面設定中使用 `Default Template` 的文章。設定為 Canvas、Full Width 或其他範本的文章不會使用它，即使它們符合顯示條件（[建立單篇文章範本](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)）。