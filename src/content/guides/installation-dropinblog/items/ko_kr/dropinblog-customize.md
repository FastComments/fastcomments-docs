스타일링 및 위젯 옵션은 [커스터마이제이션 문서](/guide-customizations-and-configuration.html)에 설명되어 있습니다.

코드로 설정하는 옵션은 Smart Snippet에서 `tenantId` 옆의 `window.fcConfigs` 객체 안에 넣습니다. 코드가 필요 없는 옵션은 스니펫을 수정하지 않고도 [위젯 커스터마이제이션 UI](https://fastcomments.com/auth/my-account/customize-widget)에서 설정할 수 있습니다.

## 어두운 배경

위젯은 페이지의 어두운 배경을 감지하여 밝은 텍스트로 전환합니다. 감지 결과가 블로그 디자인과 일치하지 않는 경우, 코드에서 `hasDarkBackground`를 설정하세요. [어두운 배경 지원](/guide-customizations-and-configuration.html#has-dark-background)을 참조하세요.

## 커스텀 CSS

위젯은 iframe 내부에 렌더링되므로, DropInBlog의 블로그 디자인 설정과 웹사이트의 CSS는 위젯에 적용되지 않습니다. 위젯 스타일은 위젯 커스터마이제이션 UI의 `Custom CSS` 아래에 추가하거나, `customCSS` 옵션으로 전달하세요. [커스텀 스타일링](/guide-customizations-and-configuration.html#custom-css)을 참조하세요.