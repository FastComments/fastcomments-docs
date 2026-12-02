위젯의 스타일과 동작은 FastComments 위젯 사용자 지정 페이지에서 또는 스니펫의 구성 객체에 옵션을 추가하여 사이트에 맞게 변경할 수 있습니다.

사용 가능한 옵션은 [사용자 지정 문서](/guide-customizations-and-configuration.html)를 참조하세요.

로그인한 Craft 사용자를 댓글 작성자로 표시하려면 [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure)를 사용하세요. SSO 검증 해시는 FastComments API 시크릿으로 계산된 HMAC-SHA256 해시이므로, 서버 측 PHP 코드에서 생성하여 템플릿에 전달해야 합니다. 브라우저 JavaScript에서 계산하거나 템플릿 출력에 API 시크릿을 노출하지 마세요.