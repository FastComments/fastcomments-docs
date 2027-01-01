Podpage의 비주얼 에디터는 페이지가 저장될 때 직접 작성한 HTML을 다시 쓸 수 있습니다. Podpage는 `<>` 소스 보기를 임베드 및 작은 스니펫에 적합하다고 설명하며, HTML이 작성된 그대로 유지되어야 하는 페이지를 위한 코드 에디터를 제공합니다.

페이지를 편집한 후 위젯이 더 이상 나타나지 않는다면, 비주얼 에디터가 FastComments 코드를 변경했을 수 있습니다. 이를 방지하려면 페이지를 코드 에디터로 전환하세요:

1. Podpage 대시보드에서 `Pages`로 이동하여 커스텀 페이지를 열고 `Edit Page`를 클릭합니다.
2. 에디터 상단에서 `Switch to the code editor`를 클릭합니다. Podpage는 페이지를 저장하고 코드 에디터에서 다시 엽니다.
3. FastComments 코드가 완전한지 확인하고, 그렇지 않다면 다시 붙여넣습니다.
4. `Save`를 클릭합니다.

비주얼 에디터로 다시 전환하면 페이지가 처음 저장될 때 페이지 HTML의 일부를 다시 쓰거나 제거할 수 있습니다.

#### Canvas 페이지

`Page Style`이 `Canvas`로 설정된 커스텀 페이지에는 콘텐츠 열이 없으므로, 위젯이 페이지 전체 너비를 채웁니다. Podpage 페이지는 Bootstrap 4를 로드하므로, FastComments 코드를 `container` 클래스가 있는 요소 안에 배치하여 위젯에 표준 콘텐츠 너비를 지정할 수 있습니다:

[inline-code-attrs-start title = 'Canvas 페이지용 컨테이너'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- FastComments 코드를 여기에 붙여넣으세요 -->
</div>
[inline-code-end]