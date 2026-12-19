#### 강의에서 댓글이 표시되는 방식

LTI 통합이 활성화되고 External App이 설치되면, FastComments는 구성한 배치(placement)에 따라 자동으로 작동합니다:

#### 과제 보기 (Assignment View)

**Assignment View** 배치가 활성화되어 있으면, 강의의 모든 과제 아래에 댓글이 자동으로 표시됩니다. 학생과 강사가 과제를 볼 때 스레드형 댓글 섹션이 나타납니다. 과제별로 추가 설정이 필요하지 않습니다.

각 과제는 자체적인 별도의 댓글 스레드를 갖습니다.

#### 리치 콘텐츠 에디터 버튼 (Rich Content Editor Button)

**Editor Button** 배치가 활성화되어 있으면, 강사는 리치 콘텐츠 에디터를 사용하는 모든 콘텐츠에 FastComments를 추가할 수 있습니다:

1. **Page**, **Quiz**, 또는 **Announcement**를 편집합니다.
2. 리치 콘텐츠 에디터 툴바에서 **FastComments** 버튼을 클릭합니다.
3. 댓글 스타일을 선택합니다: **Comments**, **Collab Chat**, 또는 **Collab Chat + Comments**. Collab Chat 스타일의 경우, 읽기 자료에 제목을 지정하고 본문 텍스트를 붙여넣습니다. [댓글 스타일](#canvas-lms-commenting-styles)을 참조하세요.
4. **Add**를 클릭합니다. FastComments가 콘텐츠에 삽입됩니다.
5. 페이지를 저장합니다.

학생이 페이지를 보면, 해당 페이지에 고유한 스레드와 함께 삽입된 FastComments가 로드됩니다.

**FastComments 링크가 대신 표시되나요?** 2026년 12월 이전에는 에디터 버튼이 토론을 삽입하는 대신 토론으로 연결되는 링크를 삽입했습니다. 해당 링크는 여전히 작동하며, 학생은 링크를 통해 토론을 열 수 있습니다. 페이지에 삽입하려면 에디터 버튼으로 FastComments를 다시 추가하세요. 삽입된 스레드는 새로운 것이므로, 학생들이 여전히 찾아야 하는 토론이 이미 있는 경우 기존 링크를 유지하세요.

#### 모듈 (Modules)

강사는 FastComments를 모듈 항목으로 추가할 수도 있으며, 이는 Collab Chat 읽기 자료를 과제로 지정하는 일반적인 방법입니다:

1. 강의의 **Modules** 페이지를 엽니다.
2. 모듈에서 **+**를 클릭하여 항목을 추가하고 **External Tool**을 선택합니다.
3. 목록에서 **FastComments**를 클릭합니다.
4. 댓글 스타일을 선택하고, Collab Chat의 경우 읽기 자료에 제목을 지정하고 본문 텍스트를 붙여넣습니다. **Add**를 클릭합니다.
5. **Add Item**을 클릭합니다. 학생이 볼 준비가 되면 항목을 게시하세요.

Canvas는 읽기 자료의 제목에서 모듈 항목의 페이지 제목을 표시합니다. 학생이 항목을 열면 읽기 자료와 그에 첨부된 Collab Chat을 볼 수 있습니다.

**External Tool 아래에 FastComments가 표시되지 않나요?** 모듈 항목 배치는 2026년 12월에 추가되었습니다. Canvas는 Developer Key가 저장될 때 도구의 배치를 읽어오므로, 그 이전에 생성된 키는 Assignment View와 Editor Button 배치만 제공합니다. Canvas 관리자는 **Admin > Developer Keys**를 열고 FastComments 키를 편집한 후 다시 저장하여 Canvas가 Configuration URL에서 구성을 다시 로드하도록 함으로써 이를 추가할 수 있습니다. 그 이전에 Dynamic Registration을 통해 FastComments가 설치된 경우, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">저희에게 문의</a>해 주시면 배치 추가를 도와드리겠습니다. 그동안 Editor Button에서 이미 모든 댓글 스타일을 사용할 수 있습니다.

#### 자동 SSO

모든 배치에서 학생은 Canvas 계정을 통해 자동으로 로그인됩니다. 이름, 이메일, 아바타는 LTI launch를 통해 동기화되며, 별도의 로그인이 필요하지 않습니다.

#### 공개 접근 차단 (권장)

기본적으로 FastComments 댓글 데이터는 공개적으로 읽을 수 있습니다. 스레드의 URL이나 API 엔드포인트를 추측할 수 있는 사람은 누구나 Canvas 외부에서도 해당 댓글을 볼 수 있습니다. 강의 토론의 경우 수강생만 볼 수 있도록 조회를 제한하는 것이 거의 확실하게 바람직합니다.

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">위젯 사용자 지정 페이지</a>를 열고 **Require SSO To View Comments**가 활성화된 규칙을 생성한 다음, 보안 수준을 **Secure SSO**로 설정하여 스레드가 서명된 LTI launch를 통해서만 로드될 수 있도록 하세요.

단일 도메인 또는 페이지에 규칙을 적용하는 방법을 포함한 전체 과정은 [Single-Sign-On으로 댓글 스레드 보호](/guide-customizations-and-configuration.html#sso-require-to-view-comments)를 참조하세요.