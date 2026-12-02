itslearning 앱은 과목의 **Add** 메뉴를 확장하며, 앱으로 생성된 리소스는 플랜에 추가할 수 있습니다.

#### 플랜에 FastComments 추가하기

1. 과목을 열고 플랜의 제목을 클릭합니다. 플랜이 과목 첫 페이지에 없다면 **Plans** 탭에서 찾으세요.
2. **Resources and activities** 섹션에서 **Add**를 클릭합니다.
3. **Show all**을 클릭하여 사용 가능한 모든 리소스 유형을 표시합니다.
4. **FastComments**를 선택합니다.
5. 플랜의 **Visibility** 설정과 리소스 설정에서 **Visible for students**를 켭니다.

플랜이 아닌 과목의 **Resources** 탭에서 추가한 리소스는 플랜에 추가되지 않습니다.

#### 스레드 식별

각 FastComments 리소스는 고유한 댓글 스레드를 가지며, LTI 리소스 링크 ID를 기준으로 구분됩니다.
#### 공개 접근 차단 (권장)

기본적으로 FastComments 댓글 데이터는 공개적으로 읽을 수 있습니다. 스레드의 URL이나 API 엔드포인트를 추측할 수 있는 사람은 그 누구든 itslearning 외부에서도 댓글을 볼 수 있습니다. 과목 토론의 경우, itslearning에서 FastComments를 실행하는 사용자만 볼 수 있도록 제한하세요.

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">위젯 사용자 지정 페이지</a>를 열고 **Require SSO To View Comments**를 활성화한 규칙을 생성한 다음, 보안 수준을 **Secure SSO**로 설정하여 서명된 LTI 실행을 통해서만 스레드를 로드할 수 있도록 하세요.

규칙을 단일 도메인이나 페이지로 범위를 지정하는 방법을 포함한 전체 과정은 [Single-Sign-On으로 댓글 스레드 보호하기](/guide-customizations-and-configuration.html#sso-require-to-view-comments)를 참조하세요.