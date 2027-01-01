Material for MkDocs는 페이지 콘텐츠 끝에 템플릿 `partials/comments.html`을 포함합니다. 테마 자체 버전의 이 파일은 비어 있습니다.

다음 코드를 `overrides/partials/comments.html`에 복사하세요:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

이 템플릿은 테마가 사이트 언어로 번역하는 제목과 빈 컨테이너를 출력합니다. 컨테이너의 `data-page` 속성은 현재 페이지의 값들을 담고 있습니다:

- `urlId`는 페이지의 댓글 스레드를 식별합니다. 사이트 내 페이지의 경로(예: `/guide/install/`, 홈페이지의 경우 `/`)입니다. 페이지는 [페이지 이동 또는 이름 변경](#mkdocs-moving-pages)에서 설명한 대로 `comments_id`를 사용하여 다른 값을 설정할 수 있습니다.
- `url`은 `site_url`로부터 생성된 페이지의 전체 URL입니다.
- `pageTitle`은 검토(moderation) 도구에서 페이지에 표시되는 제목입니다.

`tojson` 필터는 값을 이스케이프 처리하므로, 제목의 따옴표가 마크업을 깨뜨리지 않습니다. JSON에 큰따옴표가 포함되어 있으므로 `data-page` 값 주위의 작은따옴표는 유지하세요.

`page.url`은 `site_url`에 설정된 경로를 포함하지 않습니다. 동일한 FastComments 계정으로 여러 버전의 문서(예: 버전별 폴더)를 게시하는 경우, 동일한 경로를 가진 페이지들은 하나의 스레드를 공유합니다. 이를 분리하려면 값에 접두사를 추가하세요(예: `"/v2/" ~ page.url`).