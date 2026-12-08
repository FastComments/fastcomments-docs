- Joomla 4.4 이상, Joomla 5 및 6 포함
- Joomla 4.4에서는 PHP 7.4 이상, Joomla 5 및 6에서는 Joomla 자체의 요구 사항에 따라 PHP 8.1 이상
- [FastComments](https://fastcomments.com) 계정. 보안 SSO, 페이지 동기화 및 작성자 이메일 기능에는 API Secret이 필요합니다.

Joomla 3.9 및 3.10의 경우 대신 [Joomla 3 패키지](#joomla-3-and-k2)를 사용하세요.

이 확장 프로그램은 Joomla 코어에만 의존합니다. 스크립트는 인라인 스크립트 없이 Joomla의 Web Asset Manager를 통해 로드되므로, 엄격한 Content Security Policy 하에서도 위젯이 작동합니다.

`<noscript>` 폴백을 통해 JavaScript가 없는 방문자와 크롤러에게 서버에서 렌더링된 댓글이 표시됩니다.