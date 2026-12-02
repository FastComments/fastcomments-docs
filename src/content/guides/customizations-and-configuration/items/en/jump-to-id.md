[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Set *jumpToId* to the id of a comment to scroll to that comment when the widget loads. The widget loads the page the comment is on, and expands the replies above it if they are collapsed.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Scrolling to a Comment'; code-example-end]

To also open the reply box of that comment, and place the cursor in it, set *openReply* to true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Opening the Reply Box of a Comment'; code-example-end]

*openReply* has no effect without *jumpToId*. The reply box does not open if the comment cannot be replied to, for example when the comment is locked, the thread is closed, or the widget is read-only.
