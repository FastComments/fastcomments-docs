FastComments는 Canvas에서 LTI 1.3 동적 등록(Dynamic Registration)도 지원합니다. Developer Key를 생성하고 Client ID를 수동으로 복사하는 대신, Canvas가 FastComments를 자동으로 등록하며 등록 코드가 이를 FastComments 계정과 연결합니다.

#### 등록 코드 받기

1. <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">FastComments LTI 1.3 구성 페이지</a>로 이동합니다.
2. **Platform**을 **Auto-detect**로 두고 **Generate URL**을 클릭합니다.
3. 표시되는 URL을 보관합니다. 코드는 URL의 마지막 부분입니다. 생성 후 30분이 지나면 만료되며 한 번만 사용할 수 있습니다.

#### Canvas에 FastComments 등록하기

1. Canvas에 관리자로 로그인한 후 **Admin** > 내 계정 > **Apps** > **Manage**로 이동합니다.
2. **Install a New App**을 클릭하고 **Dynamic Registration**을 선택한 후 다음 **Dynamic Registration URL**을 입력합니다:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas에서 등록 코드를 요청하는 FastComments 화면이 열립니다. 이전 단계의 URL(또는 URL 끝의 코드만)을 붙여넣고 **Connect**를 클릭합니다.
4. Canvas에서 앱을 검토하고 설치를 완료합니다. FastComments는 **Assignment View**, **Rich Content Editor**, **Link Selection**(모듈 항목) 배치와 **Public** 개인정보 수준을 요청하므로, 학생과 강사의 로그인에 이름, 이메일, 아바타가 사용됩니다.

새 구성은 <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">FastComments Canvas LTI 페이지</a>에 표시되며, Developer Key로 만든 구성과 동일한 방식으로 실행됩니다. [Add to a Course](#canvas-lms-add-to-course)를 계속 진행하세요.

코드 화면에서 코드를 찾을 수 없다고 표시되면 코드가 만료되었거나 이미 사용된 것입니다. 새 URL을 생성하고 다시 시도하세요.