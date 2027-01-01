프로젝트의 루트 폴더(`mkdocs.yml`이 포함된 폴더)에 다음 폴더와 빈 파일을 생성합니다:

[inline-code-attrs-start title = '파일 위치'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

`mkdocs.yml`에 다음 설정을 추가합니다:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

이 설정들을 파일에 이미 있는 설정들과 병합합니다. `custom_dir`이 이미 설정되어 있다면 `overrides` 대신 기존 폴더를 사용하세요.

- `site_url`은 사이트가 게시되는 주소입니다. MkDocs는 이를 사용하여 각 페이지의 전체 URL을 생성하며, FastComments는 알림 이메일 및 검토 페이지의 링크에 이를 사용합니다. 인스턴트 로딩(`navigation.instant`)에도 이 설정이 필요합니다.
- `custom_dir`은 템플릿 오버라이드가 포함된 폴더입니다. 이 안의 파일은 동일한 경로의 테마 파일을 대체합니다.
- `extra_javascript` 경로는 `docs` 폴더를 기준으로 합니다.