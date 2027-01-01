각 페이지에는 고유한 댓글 스레드가 있습니다. 기본적으로 위젯은 페이지 URL을 기준으로 스레드를 식별하므로, 동일한 코드를 여러 커스텀 페이지에 붙여넣을 수 있습니다.

페이지의 slug를 변경하거나 사이트에 커스텀 도메인을 연결하면 페이지 URL이 변경됩니다. 그러면 해당 페이지에는 새로운 빈 스레드가 표시됩니다. URL이 변경되어도 동일한 스레드를 유지하려면 `urlId`를 고정 값으로 설정하세요:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = '고정 스레드 ID가 포함된 FastComments Podpage 코드'; code-example-end]

각 페이지마다 서로 다른 `urlId` 값을 사용하세요. 동일한 값을 가진 페이지는 동일한 댓글을 표시합니다. 페이지가 댓글을 받기 전에 이 값을 설정하세요. 페이지 URL 아래에 작성된 댓글은 새로운 `urlId` 아래에는 표시되지 않습니다.

자세한 내용은 [urlId 문서](/guide-customizations-and-configuration.html#url-id)를 참조하세요.