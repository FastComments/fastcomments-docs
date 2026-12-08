- Joomla 5.0 이상, Joomla 6 포함
- PHP 8.1 이상
- [FastComments](https://fastcomments.com) 계정. 보안 SSO, 페이지 동기화 및 작성자 이메일 기능을 사용하려면 API Secret도 필요합니다.

이 확장은 Joomla 코어에만 의존합니다. 스크립트는 인라인 스크립트 없이 Joomla의 Web Asset Manager를 통해 로드되므로, 엄격한 Content Security Policy 환경에서도 위젯이 정상적으로 작동합니다.

`<noscript>` 폴백을 통해 JavaScript가 없는 방문자와 크롤러에게도 서버에서 렌더링된 댓글이 표시됩니다.