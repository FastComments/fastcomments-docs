[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

將 *jumpToId* 設定為某則留言的 id，當小工具載入時即可捲動至該則留言。小工具會載入該留言所在的頁面，並在其上方的回覆被摺疊時展開它們。

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = '捲動至某則留言'; code-example-end]

若還要開啟該留言的回覆框並將游標置於其中，請將 *openReply* 設定為 true：

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = '開啟留言的回覆框'; code-example-end]

若沒有 *jumpToId*，*openReply* 將不會產生任何效果。當該留言無法回覆時，回覆框不會開啟，例如留言已被鎖定、討論串已關閉，或小工具處於唯讀模式。