[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

*jumpToId*를 댓글의 id로 설정하면 위젯이 로드될 때 해당 댓글로 스크롤됩니다. 위젯은 해당 댓글이 있는 페이지를 로드하며, 접혀 있으면 그 위의 답글들을 펼칩니다.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = '댓글로 스크롤하기'; code-example-end]

해당 댓글의 답글 상자도 열고 커서를 그 안에 위치시키려면 *openReply*를 true로 설정하세요:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = '댓글의 답글 상자 열기'; code-example-end]

*openReply*는 *jumpToId* 없이는 효과가 없습니다. 댓글에 답글을 달 수 없는 경우, 예를 들어 댓글이 잠겨 있거나 스레드가 닫혀 있거나 위젯이 읽기 전용인 경우에는 답글 상자가 열리지 않습니다.