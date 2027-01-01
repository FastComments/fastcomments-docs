위젯의 스타일링 및 구성 옵션은 [커스터마이징 문서](/guide-customizations-and-configuration.html)에 설명되어 있습니다.

Material for MkDocs 테마에서는 구성 옵션이 `docs/javascripts/fastcomments.js`의 `config` 객체에 추가됩니다. `mkdocs` 및 `readthedocs` 테마에서는 `overrides/main.html`의 `window.FastCommentsUI`에 전달되는 객체에 추가됩니다.

두 파일 중 하나를 변경한 후에는 사이트를 다시 빌드하고 배포하세요.