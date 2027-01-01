이 가이드의 스니펫은 FastComments를 Softr 사용자 계정과 연결하지 않습니다. Softr 앱에 로그인한 방문자가 자동으로 FastComments에 로그인되는 것은 아닙니다.

Softr은 사용자 정의 코드를 위해 `window.logged_in_user` 객체를 문서화하고 있으며, `softr_user_email` 및 `softr_user_full_name` 속성을 포함합니다. 이 값들은 브라우저에서 읽히는 것이므로 방문자의 신원에 대한 증거가 아닙니다.

사용자 계정을 안전하게 연결하려면 서버에서 서명된 페이로드를 사용하는 SSO(single sign-on)가 필요합니다. [SSO 문서](/guide-customizations-and-configuration.html#sso)를 참조하세요.

FastComments API 시크릿을 Custom Code 블록에 넣지 마세요. 해당 블록의 코드는 페이지를 방문하는 모든 방문자의 브라우저로 전송됩니다.