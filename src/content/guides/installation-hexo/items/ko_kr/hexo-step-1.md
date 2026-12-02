Hexo는 초기화 시 사이트의 `scripts` 폴더에 있는 모든 JavaScript 파일을 로드합니다.

Hexo 사이트의 루트 폴더(`_config.yml`이 포함된 폴더)에서 `scripts`라는 이름의 폴더가 없다면 생성하세요. 그 안에 `fastcomments.js`라는 이름의 파일을 생성합니다:

[inline-code-attrs-start title = '파일 위치'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

테마 내부의 폴더가 아닌 사이트의 `scripts` 폴더를 사용하세요. 그래야 테마가 업데이트되거나 교체되더라도 파일이 유지됩니다.