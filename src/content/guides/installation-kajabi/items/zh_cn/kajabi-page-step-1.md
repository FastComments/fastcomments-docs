Kajabi 网站页面和落地页支持自定义代码（Custom Code）块。当 FastComments 代码片段包含 `<script>` 标签时，Kajabi 会在该块中运行 JavaScript。

1. 从仪表板（Dashboard）打开 `Website` 选项卡，并在页面编辑器中打开该页面。落地页列在 `Website` > `Landing Pages` 下。
2. 打开希望评论出现的区块，然后点击 `Add block`。
3. 选择 `Custom Code`。
4. 将以下代码粘贴到 `Code` 字段中。
5. 保存页面。

[code-example-start config = {}; title = 'Kajabi 页面评论代码'; isFunctional = false; code-example-end]

每个页面都会获得自己的评论线程，由页面地址标识。

不要将代码片段粘贴到页面 `Settings` 选项卡的 `Custom Code` 区域中。Kajabi 不接受该字段中的 `<script>` 标签。