프로젝트의 루트 폴더에서 사이트를 생성하고 로컬 서버를 시작합니다:

[inline-code-attrs-start title = '사이트 미리보기'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

`http://localhost:8000/`에서 아티클을 엽니다. 위젯이 아티클 아래에 나타납니다.

`--autoreload` 옵션은 콘텐츠, 설정 파일, 테마를 감시합니다. `THEME_TEMPLATES_OVERRIDES`의 폴더는 감시하지 않으므로, `theme_overrides/article.html`을 수정한 후에는 명령을 다시 시작해야 합니다.

#### 개발 환경과 프로덕션 환경에서의 SITEURL

`pelican-quickstart`로 생성한 프로젝트에는 두 개의 설정 파일이 있습니다:

- `pelicanconf.py`는 로컬 개발에 사용되며 `SITEURL = ""`로 설정합니다. 그러면 템플릿은 `url`을 생략하고, 위젯은 브라우저에서 페이지의 주소를 사용합니다.
- `publishconf.py`는 게시된 사이트에 사용됩니다. 이 파일에서 `SITEURL`을 사이트 주소로 설정하세요. `https://`를 포함하고 끝에 슬래시는 붙이지 않습니다.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py`는 `pelicanconf.py`에서 설정을 가져오므로, `THEME_TEMPLATES_OVERRIDES`를 반복할 필요가 없습니다.

`publishconf.py`로 사이트의 프로덕션 버전을 생성한 다음, 평소 사용하는 워크플로우로 `output` 폴더를 배포합니다:

[inline-code-attrs-start title = '프로덕션 사이트 생성'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

아티클의 `urlId`는 두 버전에서 동일하므로, 로컬 미리보기에서 작성된 댓글은 게시된 아티클의 스레드에 추가됩니다.