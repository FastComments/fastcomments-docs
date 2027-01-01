프로젝트의 루트 폴더(`pelicanconf.py`가 있는 폴더)에서 `theme_overrides`라는 이름의 폴더를 생성합니다. 그 안에 `article.html`이라는 이름의 파일을 생성합니다:

[inline-code-attrs-start title = '파일 위치'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

해당 폴더를 `pelicanconf.py`에 추가합니다:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

이 값은 반드시 리스트여야 합니다. Pelican은 테마의 `templates` 폴더를 검색하기 전에 나열된 폴더에서 템플릿을 먼저 검색합니다.

상대 경로는 `pelican` 명령이 실행되는 폴더를 기준으로 해석되므로, 프로젝트의 루트 폴더에서 명령을 실행하십시오.