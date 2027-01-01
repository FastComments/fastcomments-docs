방문자가 Lovable 앱에 로그인하는 경우, Secure SSO를 통해 앱 계정으로 댓글을 작성할 수 있습니다. 이때 `CommentWidget` 엘리먼트는 사용자에 대한 서명된 데이터를 담은 `sso` prop도 함께 전달받습니다. 형식은 [Secure SSO 문서](/guide-customizations-and-configuration.html#sso-secure)에 설명되어 있습니다.

서명은 [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret)으로 생성된 HMAC-SHA256 해시입니다. 반드시 서버 코드에서 생성해야 합니다:

- TanStack Start를 사용하는 최신 Lovable 앱은 서버 코드를 앱의 서버 함수로 실행합니다.
- 이전 버전의 React 및 Vite 앱은 서버 코드를 edge function으로 실행합니다.

API secret을 컴포넌트, 브라우저에서 실행되는 다른 코드, 또는 프로젝트 채팅 메시지에 넣지 마세요. Lovable에서 `More` → `Secrets`에 추가하세요. `VITE_`로 시작하는 변수에는 저장하지 마세요. Lovable은 해당 값을 브라우저 코드에 포함시키기 때문입니다.

`FASTCOMMENTS_API_SECRET`이라는 이름으로 secret을 추가한 후, 프로젝트 채팅에서 해당 기능을 설명하세요:

[inline-code-attrs-start title = 'Secure SSO 프롬프트'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

게시하기 전에 생성된 코드를 검토하세요. API secret은 서버 코드에서만 읽혀야 하며, 사용자 정보는 서버 측 세션에서 가져와야 합니다. 브라우저가 보낸 사용자 정보에 서명하는 함수가 있다면 방문자가 다른 사용자로 댓글을 작성할 수 있게 됩니다.