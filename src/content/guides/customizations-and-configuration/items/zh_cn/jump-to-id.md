[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

将 *jumpToId* 设置为某条评论的 id，以便在组件加载时滚动到该评论。组件会加载该评论所在的页面，并在其上方的回复处于折叠状态时将其展开。

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = '滚动到某条评论'; code-example-end]

若还要打开该评论的回复框并将光标置于其中，请将 *openReply* 设置为 true：

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = '打开某条评论的回复框'; code-example-end]

如果没有 *jumpToId*，*openReply* 将不起作用。当评论无法回复时，回复框不会打开，例如评论已被锁定、话题已关闭或组件处于只读模式时。