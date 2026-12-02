스크립트는 Hexo가 시작될 때 로드됩니다. `hexo server`가 이미 실행 중이라면 중지한 후 다시 시작하여 `scripts/fastcomments.js`를 로드하세요:

[inline-code-attrs-start title = '로컬 서버 시작'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

`http://localhost:4000/`에서 게시물을 열어 댓글 위젯이 게시물 내용 아래에 나타나는지 확인하세요.

위젯이 예상대로 나타나면, 평소와 같은 방식으로 사이트를 생성하고 배포하세요. 예를 들어:

[inline-code-attrs-start title = '생성 및 배포'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean`은 캐시 파일과 이전에 생성된 파일들을 제거하므로, 모든 게시물이 새 스크립트로 다시 생성됩니다.