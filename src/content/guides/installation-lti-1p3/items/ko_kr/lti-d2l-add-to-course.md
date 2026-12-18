이 페이지는 관리자가 도구를 등록하고 배포를 생성한 후, Brightspace 강좌에 FastComments를 추가하는 방법을 다룹니다. 아직 도구가 등록되지 않았다면 먼저 D2L 등록 가이드를 참조하세요.

<div class="screenshot white-bg">
    <div class="title">Brightspace에서 유닛 토픽으로 임베드된 FastComments</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-d2l-comments-in-unit.png" alt="Brightspace 유닛 내에서 실행 중인 FastComments, 스레드 댓글과 @-멘션 선택기 표시" />
</div>

Brightspace는 두 가지 콘텐츠 작성 환경을 제공합니다: **Classic Content**와 **New Content Experience**(**Lessons**라고도 함)입니다. 두 환경 모두 FastComments를 지원하지만 메뉴 경로가 다릅니다. 아래 각 섹션에서 차이가 나는 부분은 두 가지 모두 설명합니다.

#### FastComments 도구 찾기

FastComments 도구는 강좌 콘텐츠 편집기 내에서 두 곳에 나타납니다:

1. 모듈/유닛의 **Add Existing** 버튼(구버전 Brightspace에서는 **Add Existing Activities**로 표시됨)에서 접근하는 활동 선택기입니다. 최신 Brightspace 빌드에서는 FastComments가 선택기에 바로 표시되며, 구버전에서는 **External Learning Tools** 하위 메뉴 아래에 있습니다. 어느 경로든 FastComments가 독립형 토픽으로 추가됩니다.
2. HTML 편집기 내 **Insert Stuff** 대화상자의 **LTI Advantage** 아래입니다. 이를 통해 LTI 딥 링킹 흐름을 사용하여 HTML 토픽에 FastComments를 인라인으로 임베드합니다.

두 선택기 어디에도 FastComments가 나타나지 않는다면, 해당 강좌가 속한 조직 단위(org unit)에 대해 배포가 활성화되지 않은 것입니다. Brightspace 관리자에게 **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments 도구 > **View Deployments**를 열고, 배포를 연 후 **Org Units** 아래에 강좌의 조직 단위(또는 상위 조직 단위)를 추가하도록 요청하세요.

#### 모듈에 토픽으로 FastComments 추가

Classic Content:

1. 강좌를 열고 내비게이션 바에서 **Content**를 클릭합니다.
2. 토론을 배치할 모듈을 선택합니다(또는 **Add a module**을 통해 새로 생성).
3. **Add Existing**을 클릭합니다(구버전 Brightspace: **Add Existing Activities** > **External Learning Tools**).
4. 선택기에서 **FastComments**를 클릭합니다. Brightspace가 모듈에 토픽을 생성하고 콘텐츠 보기로 돌아갑니다.
5. 새 토픽을 클릭합니다. 인라인 제목 편집기를 사용하여 `FastComments Discussion`과 같이 설명적인 이름으로 변경합니다.

New Content Experience (Lessons):

1. 강좌를 열고 **Content**를 클릭합니다.
2. 토론을 배치할 유닛과 레슨을 엽니다.
3. **Add** > **Existing Activity**를 클릭하고 **FastComments**를 선택합니다(구버전 Brightspace: **External Learning Tools** 아래에 있음).
4. 활동이 레슨에 추가됩니다.
5. 활동 제목을 클릭하여 이름을 변경합니다.

사용자(강사 또는 학생)가 토픽을 처음 열면 FastComments가 해당 리소스 링크에 대한 스레드를 초기화합니다. 스레드는 리소스 링크 ID에 바인딩되므로, 토픽의 이름 변경이나 이동은 로드되는 스레드에 영향을 주지 않습니다.

#### HTML 토픽에 FastComments 인라인 임베드

별도의 토픽이 아니라 동일한 토픽 페이지 내에서 읽기 자료, 비디오 또는 기타 콘텐츠 아래에 댓글이 표시되기를 원할 때 이 흐름을 사용합니다.

1. 모듈/레슨에서 HTML 토픽을 열거나 생성합니다.
2. **Edit HTML**을 클릭하여 Brightspace HTML 편집기를 엽니다.
3. 댓글 스레드가 표시될 위치에 커서를 놓습니다.
4. **Insert Stuff** 버튼(편집기 툴바의 퍼즐 조각 아이콘)을 클릭합니다.
5. Insert Stuff 대화상자에서 **LTI Advantage**로 스크롤하여 **FastComments**를 클릭합니다.
6. FastComments가 댓글 스타일을 요청합니다. 댓글 스레드의 경우 **Comments**를 유지하거나, **Collab Chat**(또는 **Collab Chat + Comments**)을 선택하고 학생들이 인라인으로 하이라이트하고 토론할 읽기 자료를 붙여넣습니다. **Add**를 클릭합니다. [댓글 스타일](#lti-commenting-styles)을 참조하세요.
7. Brightspace가 LTI 실행을 나타내는 플레이스홀더 블록과 함께 HTML 편집기로 돌아갑니다. 토픽에서 **Save and Close**를 클릭합니다.

토픽이 로드되면 Brightspace가 플레이스홀더를 LTI를 통해 FastComments를 자동 실행하는 iframe으로 교체합니다. 학생들은 토론 스레드를 인라인으로 볼 수 있습니다.

하나의 HTML 토픽에 여러 개의 딥 링크된 FastComments 임베드를 넣을 수 있습니다. 각 딥 링크가 고유한 리소스 링크 ID를 생성하므로 각 임베드는 자체 스레드를 갖습니다.

#### 모듈 토픽 vs 인라인 퀵링크

다음 경우에는 **모듈 토픽** 방식을 선택하세요:

- 해당 모듈 단계의 주요 활동이 토론인 경우.
- 토픽이 Brightspace의 목차, 완료 추적, Class Progress에 표시되기를 원하는 경우.

다음 경우에는 **인라인 임베드** 방식을 선택하세요:

- 댓글이 동일한 페이지의 다른 콘텐츠 아래에 위치해야 하는 경우.
- 목차에 별도의 완료 추적 항목을 원하지 않는 경우.

#### 공개 범위, 초안, 릴리스 조건

새 FastComments 토픽은 기본적으로 학생에게 보입니다. 설정하는 동안 숨기려면:

1. 콘텐츠 편집기에서 토픽 제목(Classic) 또는 활동의 점 세 개 메뉴(New Content Experience)를 클릭합니다.
2. 상태를 **Draft**(Classic)로 설정하거나 **Visibility**를 끕니다(New Content Experience).

초안 토픽은 학생에게 보이지 않습니다. 강사와 TA는 "Draft" 배지와 함께 계속 볼 수 있습니다.

토픽을 특정 그룹 또는 섹션으로 제한하려면:

1. 토픽을 엽니다.
2. 토픽 제목 메뉴 > **Edit Properties In-place**(Classic) 또는 **Edit** > **Restrictions**(New Content Experience)를 클릭합니다.
3. **Release Conditions** 아래에서 **Create**를 클릭합니다.
4. **Group enrollment** 또는 **Section enrollment**를 선택하고, 그룹/섹션을 선택한 후 저장합니다.

릴리스 조건은 FastComments 자체의 역할 매핑과 함께 적용됩니다. 토픽을 볼 수 없는 학생은 LTI 실행을 받지 못합니다.

#### 학생이 첫 실행에서 보는 것

학생이 토픽을 클릭하면(또는 임베드가 포함된 HTML 토픽을 로드하면):

1. Brightspace가 백그라운드에서 LTI 1.3 실행을 수행합니다.
2. FastComments가 학생의 이름, 이메일, 아바타 URL, LMS 역할을 수신하여 자동으로 로그인시킵니다. FastComments 로그인 프롬프트는 없습니다.
3. 해당 리소스 링크의 댓글 스레드가 Brightspace iframe 내에 렌더링됩니다.

실행 시 역할 매핑:

- Brightspace `Administrator`는 해당 스레드의 FastComments **admin**이 됩니다(전체 조정, 삭제, 차단 및 구성 접근 권한).
- Brightspace `Instructor`는 FastComments **moderator**가 됩니다(고정, 숨기기, 삭제, 차단).
- 그 외 모든 역할(`Learner`, `TeachingAssistant` 등)은 일반 댓글 작성자가 됩니다.

댓글은 학생의 Brightspace 계정에 귀속됩니다. 학생이 Brightspace에서 이름이나 아바타를 수정하면 다음 LTI 실행 시 변경 사항이 동기화됩니다.

#### 공개 접근 차단 (권장)

기본적으로 FastComments 댓글 데이터는 공개적으로 읽을 수 있습니다. 스레드의 URL이나 API 엔드포인트를 추측할 수 있는 사람은 Brightspace 외부에서도 댓글을 볼 수 있습니다. 강좌 토론의 경우 거의 확실히 수강생만 볼 수 있도록 제한하고 싶을 것입니다.

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">위젯 사용자 지정 페이지</a>를 열고 **Require SSO To View Comments**가 활성화된 규칙을 생성한 다음, 보안 수준을 **Secure SSO**로 설정하여 스레드가 서명된 LTI 실행을 통해서만 로드될 수 있도록 하세요.

규칙을 단일 도메인이나 페이지로 범위 지정하는 방법을 포함한 전체 과정은 [Single-Sign-On으로 댓글 스레드 보호](/guide-customizations-and-configuration.html#sso-require-to-view-comments)를 참조하세요.

#### iframe 높이 및 크기 조정

FastComments는 모든 스레드 렌더링과 콘텐츠 변경(새 댓글, 답글 펼치기) 시 `org.imsglobal.lti.frameResize` postMessage를 보냅니다. Brightspace는 이 메시지를 수신하여 iframe 높이를 조정하므로 스레드가 잘리지 않고 내부 스크롤바가 표시되지 않습니다.

iframe이 고정된 짧은 높이로 유지되는 경우:

- 강좌가 HTTPS를 통해 로드되는지 확인하세요. Brightspace의 postMessage 리스너는 혼합 콘텐츠 프레임을 거부합니다.
- 브라우저 확장 프로그램이 postMessage 채널을 차단하지 않는지 확인하세요.
- HTML 토픽의 인라인 임베드의 경우, 주변 HTML이 iframe을 고정 높이 컨테이너로 감싸지 않아야 합니다. 부모 요소에서 인라인 `style="height: ..."`를 제거하세요.

#### Brightspace 관련 주의 사항

**Add Existing 선택기에 도구가 표시되지 않음.** 이 강좌의 조직 단위에 대해 배포가 활성화되지 않은 것입니다. 관리자가 배포의 **Org Units** 목록에 조직 단위(또는 상위 단위)를 추가해야 합니다. 도구 등록만으로는 충분하지 않으며, 배포가 어떤 강좌가 도구를 볼 수 있는지 결정합니다.

**실행 시 `deployment_id` 불일치.** FastComments는 등록에 대해 처음 본 `deployment_id`를 TOFU 방식으로 고정합니다. 관리자가 원래 배포를 삭제하고 새 배포를 생성하면, 새 배포에서의 실행은 배포 불일치 오류로 거부됩니다. 해결 방법은 FastComments를 다시 등록하는 것입니다(새 등록 URL 생성(<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">여기서 받기</a>) 후 Dynamic Registration을 다시 실행). 이전 구성 레코드는 교체됩니다.

**도구는 실행되지만 "Invalid LTI launch" 표시.** 강좌가 배포가 커버하는 테넌트/조직 구조와 다르거나, 등록 후 배포가 비활성화되었을 수 있습니다. **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments > **Enabled** 토글과 배포의 조직 단위 목록을 다시 확인하세요.

**FastComments 내에서 이름과 역할이 누락됨.** Brightspace는 Names and Role Provisioning Services(NRPS) 클레임과 함께 LTI 실행을 보냅니다. 강좌가 구버전 LTI 1.1 링크에서 업그레이드된 경우, 실행에 `name`과 `email` 클레임이 없습니다. **Add Existing**을 통해 FastComments 토픽을 다시 추가하세요(기존 링크를 마이그레이션하지 마세요). 그러면 실행이 LTI 1.3을 사용합니다.

**임베드가 자동 SSO 대신 로그인 화면 표시.** HTML 토픽이 **Insert Stuff** > **LTI Advantage**를 통하지 않고 FastComments를 가리키는 일반 `<iframe>`으로 삽입된 것입니다. 일반 iframe은 LTI 실행을 건너뛰고 사용자를 공개 FastComments 페이지로 보냅니다. iframe을 삭제하고 Insert Stuff 흐름을 통해 다시 삽입하세요.