스니펫은 모든 게시물에서 동일하며, FastComments는 각 게시물마다 별도의 스레드를 유지합니다. 기본적으로 위젯은 위젯이 있는 페이지의 주소를 기준으로 스레드를 식별합니다. DropInBlog 게시물은 고유한 주소를 가지고 있습니다. 예를 들어 `https://example.com/blog/my-first-post` 또는 `https://example.com/blog/?p=my-first-post`와 같으므로 각 게시물은 자체 댓글을 표시합니다.

게시물의 slug를 변경하거나, 블로그를 다른 주소로 이동하거나, `?p=` 없이 깔끔한 URL을 제공하는 DropInBlog의 SEO Supercharger를 활성화하면 해당 주소가 변경됩니다. 그러면 게시물은 새로운 빈 스레드를 표시하고, 기존 댓글은 이전 주소에 그대로 남아 있습니다. 기존 댓글을 새 주소로 이전하려면 [페이지 마이그레이션](/guide-migrations.html#migrating-pages)을 참조하거나, 블로그 전체가 새 도메인으로 이동하는 경우 [도메인 마이그레이션](/guide-migrations.html#migrating-domains)을 참조하세요.

스레드 식별 방식에 대한 자세한 내용과 고정 `urlId` 설정 방법은 [댓글이 페이지 및 아티클에 연결되는 방식](/guide-customizations-and-configuration.html#url-id)을 참조하세요.