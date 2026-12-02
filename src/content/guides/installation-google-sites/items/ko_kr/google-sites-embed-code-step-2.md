다음 코드를 임베드 코드 상자에 붙여넣은 후, **다음**과 **삽입**을 클릭하세요.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Google Sites FastComments 코드'; code-example-end]

각 페이지마다 강조된 두 값을 변경하세요:

- `urlId`는 댓글 스레드를 식별합니다. 각 페이지마다 다른 값을 사용하세요. 예를 들어 `'about-page'` 또는 `'contact-page'`입니다. 동일한 `urlId`를 사용하는 페이지는 동일한 스레드를 표시합니다.
- `url`은 페이지의 게시된 주소입니다. 알림 이메일 등에서 페이지로 연결되는 링크에 사용됩니다.

Google Sites는 사이트의 페이지 주소가 아닌 Google 도메인에서 제공되는 별도의 프레임에서 임베드 코드를 실행합니다. `urlId`가 없으면 위젯이 해당 프레임의 주소를 사용하는데, 이 주소는 페이지를 로드할 때마다 변경되므로 스레드를 다시 찾을 수 없습니다. 모든 임베드에 `urlId`를 설정하세요.