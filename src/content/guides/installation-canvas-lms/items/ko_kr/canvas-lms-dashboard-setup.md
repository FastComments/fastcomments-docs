#### LTI 설정으로 이동

<a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">FastComments LTI 설정 페이지</a>로 이동하세요.

설정 페이지는 각 단계를 안내하는 가이드 마법사를 사용합니다. **1단계: 생성**에서 시작하게 됩니다.

#### 새 LTI 구성 만들기

다음 필드를 작성하세요:

- **구성 이름(Configuration Name)** - 이 구성을 식별하기 위한 선택적 라벨입니다(여러 Canvas 인스턴스를 연결하는 경우 유용합니다).
- **플랫폼 URL(Platform URL)** - Canvas 인스턴스 URL입니다(예: `https://yourschool.instructure.com`). 이 필드는 필수입니다.

#### 배치 위치 선택

플랫폼 URL 아래에서 FastComments가 Canvas 과정에 표시될 위치를 선택할 수 있습니다. 두 배치 위치는 모두 기본적으로 활성화되어 있습니다:

- **과제 보기(Assignment View)** - 과제 아래에 댓글이 자동으로 표시됩니다.
- **리치 콘텐츠 편집기 버튼(Rich Content Editor Button)** - 강사가 리치 콘텐츠 편집기의 툴바 버튼을 사용하여 페이지, 퀴즈, 공지사항에 FastComments를 삽입할 수 있습니다.

하나 또는 둘 다 활성화할 수 있습니다. 최소 하나의 배치 위치는 활성화되어 있어야 합니다.

FastComments는 또한 항상 모듈 항목(**모듈 > + > 외부 도구**)으로 사용할 수 있으며, 이는 강사가 보통 Collab Chat 읽기를 추가하는 방식입니다. [댓글 스타일](#canvas-lms-commenting-styles)을 참조하세요.

**구성 만들기(Create Configuration)**를 클릭하세요.

#### 구성 URL 복사

구성을 만든 후 마법사는 **2단계: 연결**로 진행됩니다. 페이지 상단에 **구성 URL(Configuration URL)**이 눈에 띄게 표시되며 **복사(Copy)** 버튼이 함께 제공됩니다.

이 URL을 복사하세요. 다음 단계에서 Canvas에서 개발자 키를 만들 때 필요합니다.

또한 이 페이지에는 Canvas에서 수행해야 하는 작업에 대한 번호가 매겨진 지침과, **클라이언트 ID(Client ID)** 및 선택적 **배포 ID(Deployment ID)**를 입력할 수 있는 필드가 표시됩니다.