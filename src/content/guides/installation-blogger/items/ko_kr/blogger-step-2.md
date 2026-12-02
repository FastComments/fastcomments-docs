테마 코드에서 `<data:post.body/>` 태그를 찾습니다. Blogger는 이 태그를 각 게시물의 내용으로 대체합니다. 다음 코드를 바로 뒤에 붙여넣습니다:

[inline-code-attrs-start title = 'Blogger FastComments 코드'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

FastComments에 로그인한 상태라면, 스니펫에는 `demo` 대신 귀하의 테넌트 ID가 포함되어 있습니다. 여전히 `tenantId: 'demo'`로 표시된다면, 로그인한 후 이 페이지를 새로고침하거나 `demo`를 귀하의 테넌트 ID로 교체하세요.

테마를 저장하려면 `Save`를 클릭합니다.

이 코드는 다음과 같이 작동합니다:

- `<b:if cond='data:blog.pageType == "item"'>`은 위젯을 개별 게시물 페이지로 제한합니다. Blogger는 게시물 페이지에 `item`, 홈 페이지에 `index`, 아카이브 페이지에 `archive`를 페이지 유형으로 보고하므로, 여러 게시물을 나열하는 페이지에는 위젯이 렌더링되지 않습니다.
- `expr:` 속성은 게시물 ID, 고유 링크 및 제목을 컨테이너 요소에 기록합니다. `data:post.id`는 숫자 형식의 게시물 ID이며 `urlId`로 사용되므로, 게시물의 고유 링크가 변경되어도 댓글 스레드는 해당 게시물에 계속 연결됩니다. `data:post.url`은 알림 및 검토 도구에서 게시물로 연결되는 링크로 저장됩니다.
- Blogger 테마는 XML 문서입니다. `//<![CDATA[` 및 `//]]>` 줄은 스크립트를 문자 데이터로 표시하여 테마 파서가 이를 마크업으로 해석하지 않도록 합니다.

테마에 `<data:post.body/>`가 두 번 이상 포함되어 있다면, 그 중 하나 뒤에만 코드를 추가하세요. 위젯은 페이지에서 `fastcomments-widget` 아이디를 가진 첫 번째 요소에 렌더링됩니다.

게시된 게시물을 열어 게시물 내용 아래에 댓글 위젯이 나타나는지 확인합니다.