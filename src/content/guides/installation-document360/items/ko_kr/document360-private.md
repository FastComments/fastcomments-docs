Document360의 `Private` 및 `Mixed` 읽기 권한 설정은 누가 아티클을 열 수 있는지를 제어합니다. 이 설정은 FastComments에 저장되는 댓글에 대한 접근 권한을 제어하지 않습니다. 기본적으로 FastComments의 댓글 데이터는 공개적으로 접근 가능합니다.

이 가이드의 코드는 로그인한 Document360 읽기 사용자를 FastComments에 전달하지 않습니다. 비공개 지식 베이스의 읽기 사용자는 공개 지식 베이스의 읽기 사용자와 동일한 방식으로 댓글을 작성합니다.

FastComments는 Single Sign-On(SSO)을 통해 댓글 작성자를 인증할 수 있으며, 댓글 읽기 및 쓰기를 SSO 사용자로 제한할 수도 있습니다. 보안 SSO를 사용하려면 각 사용자에 대해 서명된 페이로드를 생성하는 서버가 필요합니다. FastComments는 Document360용으로 미리 만들어진 SSO 통합을 제공하지 않습니다.

[SSO 문서](/guide-customizations-and-configuration.html#sso) 및 [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments)를 참조하세요.