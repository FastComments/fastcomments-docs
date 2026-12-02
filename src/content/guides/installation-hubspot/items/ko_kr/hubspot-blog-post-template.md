`templateType: blog_post` 주석이 달린 템플릿 파일(코딩된 블로그 포스트 템플릿)은 HubL로 위젯을 렌더링할 수 있습니다. 이 방법은 `urlId`를 포스트 ID로 설정하며, 포스트의 URL 슬러그가 변경되어도 이 값은 동일하게 유지됩니다.

디자인 관리자에서 템플릿을 만들고 편집하려면 HubSpot에서 Design tools 권한이 필요합니다.

1. HubSpot 계정에서 `Content` > `Design Manager`로 이동합니다. 계정에 `More` 메뉴가 표시되는 경우 `More` > `Content` > `Design Manager`로 이동합니다.
2. 탐색기에서 블로그에서 사용 중인 블로그 포스트 템플릿을 클릭합니다. 템플릿이 코드 편집기에 표시됩니다.
3. HubSpot 댓글 모듈을 출력하는 블록을 찾습니다. HubSpot의 보일러플레이트 테마에서는 다음과 같이 표시됩니다:

[inline-code-attrs-start title = '블로그 포스트 템플릿의 HubSpot 댓글 모듈'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. 해당 블록을 아래 스니펫으로 교체합니다. 템플릿에 댓글 블록이 없는 경우, `content.post_body`를 출력하는 요소 뒤에 스니펫을 추가합니다.

[inline-code-attrs-start title = 'HubSpot 블로그 포스트 템플릿 스니펫'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. `Preview` 드롭다운을 사용하여 템플릿을 확인한 후 `Publish changes`를 클릭합니다.

`demo`를 귀하의 테넌트 ID로 교체하세요. 테넌트 ID는 [FastComments 계정의 코드 스니펫](https://fastcomments.com/auth/my-account/get-acct-code)에서 확인할 수 있습니다.

이 스니펫은 다음 HubL 변수를 사용합니다:

- `content.id`: 블로그 포스트의 고유 ID입니다. [urlId](/guide-customizations-and-configuration.html#url-id)로 사용되어 각 포스트가 자체 스레드를 갖게 됩니다.
- `content.absolute_url`: 포스트의 전체 URL입니다. FastComments는 알림 이메일 및 검토 페이지에서 포스트로 연결하는 데 이 값을 사용합니다.
- `content.name`: 포스트 제목으로, 검토 도구에서 사용할 수 있도록 스레드와 함께 저장됩니다.

`escape_js` 필터는 값을 이스케이프 처리하여 제목이나 URL에 포함된 따옴표가 JavaScript 문자열을 깨뜨리지 않도록 합니다.

블로그 포스트 템플릿이 HubSpot 마켓플레이스에서 설치한 테마와 같이 직접 편집할 수 없는 테마에 속한 경우, HubSpot의 [자식 테마 문서](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes)에서 자식 테마를 만들고 부모 테마의 템플릿을 재정의하는 방법을 설명합니다. 계정이 가질 수 있는 자식 테마의 수는 HubSpot 구독에 따라 다릅니다.