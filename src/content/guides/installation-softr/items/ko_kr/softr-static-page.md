이 단계들은 Softr Classic 앱에 적용됩니다.

1. Softr Studio에서 앱을 열고 댓글이 있어야 하는 페이지로 이동합니다.
2. 블록을 추가하고 `Static`을 선택한 다음 `Custom code`를 선택합니다.
3. 블록 설정을 열고 다음 코드를 붙여넣습니다:

[code-example-start config = {}; title = 'FastComments Softr 코드'; code-example-end]

FastComments에 로그인되어 있다면, 위 스니펫에 귀하의 테넌트 ID가 포함되어 있습니다. 스니펫의 테넌트 ID가 `demo`인 경우, 로그인 후 이 페이지를 새로고침하거나 `demo`를 귀하의 테넌트 ID로 교체하세요.

`Preview`를 클릭하여 페이지를 확인한 후, 앱을 게시합니다.

위젯은 페이지 URL로 댓글 스레드를 식별하므로, 동일한 코드를 여러 정적 페이지에 추가할 수 있으며 각 페이지는 자체 스레드를 갖게 됩니다. Item Details 블록이 포함된 페이지에는 대신 [item details](#softr-item-details) 코드를 사용하세요.