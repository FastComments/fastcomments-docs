Kajabi 웹사이트 페이지와 랜딩 페이지는 Custom Code 블록을 지원합니다. Kajabi는 이 블록에서 `<script>` 태그로 감싸진 JavaScript를 실행하며, FastComments 스니펫에는 이 태그가 포함되어 있습니다.

1. 대시보드에서 `Website` 탭을 열고 페이지 편집기에서 해당 페이지를 엽니다. 랜딩 페이지는 `Website` > `Landing Pages` 아래에 나열됩니다.
2. 댓글이 표시될 섹션을 열고 `Add block`을 클릭합니다.
3. `Custom Code`를 선택합니다.
4. 다음 코드를 `Code` 필드에 붙여넣습니다.
5. 페이지를 저장합니다.

[code-example-start config = {}; title = 'Kajabi 페이지 댓글 코드'; isFunctional = false; code-example-end]

각 페이지는 페이지 주소로 식별되는 자체 댓글 스레드를 받습니다.

스니펫을 페이지 `Settings` 탭의 `Custom Code` 영역에 붙여넣지 마세요. Kajabi는 해당 필드에서 `<script>` 태그를 허용하지 않습니다.