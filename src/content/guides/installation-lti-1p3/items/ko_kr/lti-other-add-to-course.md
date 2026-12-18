FastComments가 플랫폼에 등록되면 강사는 플랫폼의 표준 외부 도구 흐름을 사용하여 강의 콘텐츠에 이를 추가합니다. 이 페이지에서는 Sakai 23.x와 Schoology Enterprise를 다룹니다.

#### 공개 접근 차단 (권장)

기본적으로 FastComments 댓글 데이터는 두 플랫폼 모두에서 공개적으로 읽을 수 있습니다. 스레드의 URL이나 API 엔드포인트를 추측할 수 있는 사람은 누구나 Sakai나 Schoology 외부에서도 댓글을 볼 수 있습니다. 강의 토론의 경우 수강생만 볼 수 있도록 제한하는 것이 거의 확실하게 바람직합니다.

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">위젯 사용자 지정 페이지</a>를 열고 **Require SSO To View Comments**가 활성화된 규칙을 생성한 다음, 보안 수준을 **Secure SSO**로 설정하여 서명된 LTI 실행을 통해서만 스레드를 로드할 수 있도록 하세요.

단일 도메인이나 페이지에 규칙을 적용하는 방법을 포함한 전체 과정은 [Single-Sign-On으로 댓글 스레드 보호](/guide-customizations-and-configuration.html#sso-require-to-view-comments)를 참조하세요.

#### Sakai

**1. 사이트에 FastComments 추가**

사이트 관리자가 사이트별로 도구를 활성화합니다:

1. 사이트를 열고 왼쪽 탐색에서 **Site Info**를 클릭합니다.
2. **Manage Tools**를 클릭합니다.
3. **External Tools** 목록으로 스크롤하여 **FastComments**를 켭니다.
4. **Continue**를 클릭하고 도구 목록을 검토한 후 **Finish**를 클릭합니다.

이제 FastComments가 사이트의 왼쪽 탐색 항목으로 표시됩니다.

**2. 왼쪽 탐색 항목 순서 변경**

**Site Info** > **Tool Order**로 이동합니다. **FastComments**를 원하는 위치로 드래그하고 **Save**를 클릭합니다. 이 화면에서 탐색 라벨의 이름을 변경하거나 수강생에게 숨길 수도 있습니다.

**3. Lessons 페이지에 인라인 삽입**

독립적인 왼쪽 탐색 도구가 아닌 Lessons 페이지 안에 직접 FastComments를 배치하려면:

1. 사이트에서 **Lessons** 도구를 엽니다.
2. **Add Content** > **Add External Tool**을 클릭합니다.
3. 목록에서 **FastComments**를 선택합니다.
4. 등록 시 FastComments가 Deep Linking을 광고했다면, Sakai가 FastComments 댓글 스타일 선택기를 엽니다: **Comments**를 유지하거나 **Collab Chat**(또는 **Collab Chat + Comments**)을 선택하고 읽기 자료를 붙여넣은 후 **Add**를 클릭합니다. Deep Linking이 광고되지 않았다면, Sakai는 댓글이 포함된 기본 실행 링크를 삽입합니다.
5. Lessons 항목을 저장합니다.

각 삽입된 인스턴스는 해당 리소스 링크에 범위가 지정된 자체 스레드를 갖습니다.

**4. 수강생 접근을 위한 권한 조정**

Sakai는 Realms를 통해 외부 도구 실행을 제어합니다. 수강생이 FastComments를 실행할 수 있는지 확인하려면:

1. Sakai 관리자로 로그인하고 **Administration Workspace** > **Realms**를 엽니다.
2. 관련 realm을 엽니다(예: `!site.template.course` 또는 특정 사이트 realm).
3. `access` 역할에 `lti.launch`가 활성화되어 있고 **external.tools** 그룹의 역할 권한이 부여되어 있는지 확인합니다.
4. realm을 저장합니다.

사이트 수준 재정의의 경우, 관리자는 **Site Info** > **Tool Order**에서 역할별로 FastComments를 숨기거나 표시하여 역할별 도구 가시성을 조정할 수 있습니다.

**5. 수강생에게 보이는 화면**

수강생은 FastComments 왼쪽 탐색 항목을 클릭하거나(또는 삽입된 Lessons 블록으로 스크롤하여) 스레드 댓글 보기로 바로 이동합니다. SSO는 자동입니다: Sakai가 LTI 실행 시 사용자 신원을 전송하고 FastComments가 Sakai 계정으로 로그인시킵니다.

역할 매핑:

- Sakai `Instructor` -> FastComments 중재자
- Sakai `Admin` (Administration Workspace의 관리자) -> FastComments 관리자
- Sakai `Student` / `access` -> FastComments 댓글 작성자

**6. Sakai 주의 사항**

- **Manage Tools에 도구가 보이지 않음.** External Tools 목록에 FastComments가 나타나지 않으면, Sakai 관리자가 도구 레지스트리(**Administration Workspace** > **External Tools** > **FastComments**)를 열고 **Stealthed**를 `false`로 설정해야 합니다. Stealthed 도구는 사이트별 Manage Tools 선택기에서 숨겨집니다.
- **세션 공유 브라우저에서 실행 실패.** Sakai의 포털 CSRF 토큰은 브라우저 세션에 바인딩됩니다. 수강생이 다른 탭에서 두 개의 Sakai 사이트에 로그인되어 있거나 오래된 세션이 있으면, 실행이 403을 반환합니다. 해결 방법: 다른 Sakai 탭을 닫고, 로그아웃한 후 다시 로그인하고 재실행합니다. 클러스터 전체에서 이 문제가 발생하면 관리자가 `sakai.csrf.token.cache.ttl`을 늘릴 수도 있습니다.
- **프레임 삽입.** `sakai.properties`의 `lti.frameheight`가 충분히 큰지(600 이상) 확인하여 Lessons 페이지 안에서 댓글 스레드가 잘리지 않도록 하세요.

#### Schoology

Schoology Enterprise에는 두 가지 설치 시나리오가 있습니다. 강의에 도구를 추가하기 전에 어느 것이 해당되는지 확인하세요.

**1. 두 가지 설치 시나리오**

- **(a) 엔터프라이즈 수준 설치.** Schoology 시스템 관리자가 조직 수준에서 FastComments를 설치하고 모든 강의 또는 특정 강의 템플릿에 할당했습니다. 강사는 설치를 건너뛰고 바로 "Add Materials"로 이동합니다.
- **(b) 강사 직접 설치.** 강사가 **Course Options** > **External Tools** > **Install LTI Apps**에서 단일 강의에 도구를 설치합니다. 직접 설치를 위해서는 시스템 관리자가 먼저 조직 수준에서 FastComments 앱을 승인했어야 합니다.

**2. 강의 자료로 FastComments 추가**

강의 내에서:

1. 강의를 열고 **Materials**로 이동합니다.
2. **Add Materials** > **Add File/Link/External Tool**을 클릭합니다.
3. **External Tool**을 선택합니다.
4. 등록된 도구 목록에서 **FastComments**를 선택합니다.
5. **Name**(수강생이 자료 목록에서 보는 이름)과 선택 사항인 **Description**을 설정합니다.
6. **Enable Grading**(성적 전달)은 **OFF**로 둡니다. FastComments는 Schoology에 성적을 보고하지 않으므로 성적 전달을 활성화하면 빈 성적표 열이 생성됩니다.
7. **Submit**을 클릭합니다.

이제 자료가 강의 자료 목록에 나타나며, 클릭하면 FastComments 스레드가 열립니다.

**3. Rich Text 편집기를 통한 인라인 삽입**

등록 시 시스템 관리자가 FastComments에 대해 Deep Linking 배치를 활성화했다면, 강사는 모든 Rich Text 필드(과제 지침, 페이지 본문, 토론 프롬프트) 안에 댓글 스레드를 삽입할 수 있습니다:

1. 대상 페이지에서 Rich Text 편집기를 엽니다.
2. 도구 모음에서 **External Tool**(퍼즐 조각) 아이콘을 클릭합니다.
3. **FastComments**를 선택합니다.
4. FastComments 댓글 스타일 선택기에서 **Comments**를 유지하거나 Collab Chat 스타일을 선택하고 읽기 자료를 붙여넣은 후 **Add**를 클릭합니다. [댓글 스타일](#lti-commenting-styles)을 참조하세요.
5. 페이지를 저장합니다.

Rich Text 편집기에 External Tool 버튼이 나타나지 않으면, 이 테넌트에서 이 도구에 대해 Deep Linking이 비활성화된 것입니다. 아래 주의 사항을 참조하세요.

**4. 가시성 및 섹션 할당**

Schoology는 Course Options를 통해 섹션별로 도구 가용성을 관리합니다:

1. 강의에서 **Course Options** > **External Tools**를 클릭합니다.
2. 설치된 각 LTI 앱에 대해 강의의 모든 섹션에서 사용 가능하게 할지 또는 특정 섹션에서만 사용 가능하게 할지 제어할 수 있습니다.
3. FastComments를 특정 섹션으로 제한하려면 도구가 보이지 않아야 하는 섹션의 체크를 해제합니다.
4. 섹션 수준 접근은 FastComments에 대한 **Add Materials** > **External Tool** 항목을 볼 수 있는 섹션도 제어합니다.

**5. 수강생에게 보이는 화면**

수강생은 FastComments 자료를 클릭하거나(또는 인라인 삽입으로 스크롤하여) 스레드 토론으로 이동합니다. SSO는 Schoology LTI 실행을 통해 Schoology 계정으로 자동 처리됩니다.

역할 매핑:

- Schoology `Administrator` -> FastComments 관리자
- Schoology `Instructor` -> FastComments 중재자
- Schoology `Student` -> FastComments 댓글 작성자

**6. Schoology 주의 사항**

- **엔터프라이즈 전용.** 개인 및 무료 Schoology 계정은 LTI 1.3 도구를 설치할 수 없습니다. 테넌트가 무료 티어인 경우 Course Options에 **External Tools** 옵션이 없습니다. FastComments를 사용하려면 Schoology Enterprise로 업그레이드하세요.
- **테넌트 기본값으로 Deep Linking 비활성화.** 일부 Schoology 테넌트는 조직 수준에서 Deep Linking 배치를 제한합니다. 이 경우 강사는 **Add Materials** > **External Tool** 흐름만 볼 수 있고 Rich Text 편집기의 External Tool 버튼은 볼 수 없습니다. 인라인 삽입을 활성화하려면 시스템 관리자가 **System Settings** > **Integration** > **LTI 1.3** > **FastComments**로 이동하여 **Content Item / Deep Linking** 배치를 활성화한 후 저장합니다.
- **섹션별 할당 재정의.** FastComments가 엔터프라이즈 수준에서 할당되었지만 강사가 **Add Materials**에서 볼 수 없는 경우, 해당 강의의 섹션이 조직 수준 할당에서 제외된 것입니다. 시스템 관리자에게 FastComments 앱 할당에 해당 섹션을 추가하도록 요청하세요.
- **자료 이름 vs. 스레드 식별.** Schoology에서 자료 이름을 변경해도 댓글 스레드는 이동하지 않습니다. 스레드는 LTI 리소스 링크 ID를 기준으로 하므로 이름을 변경해도 동일한 스레드가 유지됩니다; 자료를 삭제하고 다시 만들면 새로운 빈 스레드가 생성됩니다.