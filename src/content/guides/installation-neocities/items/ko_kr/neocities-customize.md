스타일링 및 위젯 옵션은 [커스터마이제이션 문서](/guide-customizations-and-configuration.html)에 설명되어 있습니다.

코드에서 설정하는 옵션은 `window.FastCommentsUI`에 전달되는 객체에 넣습니다. 코드가 필요 없는 옵션은 [위젯 커스터마이제이션 UI](https://fastcomments.com/auth/my-account/customize-widget)에서 설정할 수 있습니다.

## 어두운 배경

위젯은 페이지의 어두운 배경을 감지하여 밝은 텍스트로 전환합니다. 감지 결과가 사이트의 디자인과 맞지 않는 경우, 코드에서 `hasDarkBackground`를 설정하세요. [어두운 배경 지원](/guide-customizations-and-configuration.html#has-dark-background)을 참조하세요.

## 커스텀 CSS

위젯은 iframe 내부에 렌더링되므로 Neocities 사이트의 CSS 파일은 위젯에 적용되지 않습니다. 위젯 스타일은 위젯 커스터마이제이션 UI의 `Custom CSS` 아래에 추가하거나, `customCSS` 옵션으로 전달하세요. [커스텀 스타일링](/guide-customizations-and-configuration.html#custom-css)을 참조하세요.

위젯의 기본 스타일을 제거하고 빈 상태에서 스타일링하려면 [모든 기본 스타일 비활성화](/guide-customizations-and-configuration.html#no-styles)를 참조하세요.