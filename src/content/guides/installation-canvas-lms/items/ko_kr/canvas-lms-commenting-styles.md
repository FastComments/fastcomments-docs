강사가 Page, Quiz, Announcement 또는 Module에 FastComments를 추가할 때마다, FastComments는 어떤 댓글 스타일을 사용할지 물어봅니다. 이는 Moodle, Open LMS, Chamilo 및 Open edX 플러그인과 동일한 세 가지 스타일입니다.

<div class="screenshot white-bg">
    <div class="title">Canvas에서 댓글 스타일 선택하기</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="Canvas의 External Tool을 통한 링크 리소스 대화 상자 내 FastComments 댓글 스타일 선택기" />
</div>

#### Comments

스레드형 토론입니다. 사용자는 댓글을 작성하고, 답글을 달고, 투표하고, 멘션을 사용합니다. **Comments**가 기본값으로 선택되어 있으며, 이전 버전의 통합과 동일한 댓글 스레드를 추가합니다. 따라서 댓글만 원하는 강사는 **Add**를 클릭하면 끝납니다.

과제 아래의 댓글(**Assignment View** 배치)은 항상 이 스타일을 사용합니다. 여기서는 아무것도 묻지 않습니다.

#### Collab Chat

읽기 자료에 대한 소셜 주석(Annotation)용입니다. 강사는 읽기 자료에 제목을 지정하고 텍스트(문서, 웹 페이지 또는 기타 출처에서)를 붙여넣습니다. 제목, 목록, 링크, 표 및 서식은 유지됩니다. 이미지는 `https`를 통해 로드되는 경우 유지됩니다.

학생들은 Canvas에서 읽기 자료를 열고 원하는 구절을 하이라이트한 후, 바로 옆에 열리는 채팅에서 해당 구절에 대해 토론합니다. 강의의 모든 사람이 하이라이트된 구절을 볼 수 있으며 각 토론에 참여할 수 있습니다. 읽기 자료 위의 막대에는 토론 수와 온라인 상태인 사람이 표시됩니다.

<div class="screenshot white-bg">
    <div class="title">Canvas 모듈의 Collab Chat 읽기 자료</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-reading.png" alt="하이라이트된 구절과 하나의 토론을 보여주는 Collab Chat 막대가 있는 Canvas의 읽기 자료" />
</div>

#### Collab Chat + Comments

인라인 토론이 포함된 동일한 읽기 자료에, 읽기 자료 전체에 대한 토론을 위한 스레드형 댓글 섹션이 아래에 추가됩니다.

#### 읽기 자료에 대한 참고 사항

- **각 배치에는 자체 토론이 있습니다.** 두 강의에 추가되었거나 다음 학기 강의로 복사된 읽기 자료는 각각 새로운 토론으로 시작합니다. 읽기 자료의 텍스트는 공유됩니다.
- **변경 사항이 있으면 새 읽기 자료를 추가하세요.** 하이라이트는 읽기 자료의 정확한 텍스트에 고정됩니다. 학생들이 토론을 시작한 후에는 기존 토론이 옮겨지기를 기대하기보다 수정된 버전에 대해 새 읽기 자료를 추가하세요.
- **붙여넣은 콘텐츠는 정리됩니다.** 스크립트, 스타일, 임베디드 프레임 및 일반 문서 서식이 아닌 다른 모든 것은 읽기 자료가 저장될 때 제거됩니다. 읽기 자료는 정리 후 약 500 KB의 텍스트까지 가능합니다.
- **이미지는 원본 호스트에서 로드됩니다.** 읽기 자료에 붙여넣은 이미지는 Canvas 페이지 주소를 전송하지 않고 호스팅된 위치에서 로드되지만, 해당 호스트는 학생의 IP 주소를 볼 수 있습니다. 기관이 신뢰하는 호스트의 이미지를 사용하세요.