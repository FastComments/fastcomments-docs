레코드를 표시하는 페이지는 컴포넌트를 임포트하고 레코드의 값들을 전달해야 합니다. 이 예제에서 페이지는 블로그 포스트를 `post`라는 변수로 로드했습니다:

[inline-code-attrs-start title = '블로그 포스트 페이지의 댓글'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// 페이지의 JSX에서, 포스트 내용 뒤에:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

변수 이름, 필드 이름, 경로는 프로젝트에 따라 다릅니다. 프로젝트에서 `@` 임포트 별칭을 정의하지 않은 경우, 컴포넌트에 대한 상대 경로를 사용하세요.

#### 값

- `urlId`는 댓글 스레드를 식별합니다. 레코드의 데이터베이스 ID처럼 변경되지 않는 값을 사용하세요. 대신 슬러그를 사용하면, 슬러그를 변경할 때 새로운 스레드가 시작됩니다. [urlId](/guide-customizations-and-configuration.html#url-id)를 참조하세요.
- `url`은 알림 이메일 및 검토 링크에 사용됩니다. 배포된 앱의 주소를 사용하여 이메일의 링크가 Lovable 미리보기를 가리키지 않도록 하세요.
- `pageTitle`은 검토 도구에서 사용하기 위해 스레드와 함께 저장됩니다.

레코드를 표시하지 않는 페이지에서는 `urlId="about"`처럼 `urlId`에 고정 값을 사용하세요. 각각 자체 스레드를 가져야 하는 페이지는 서로 다른 값을 필요로 합니다.

방문자가 전체 페이지 로드 없이 한 포스트에서 다른 포스트로 이동할 때, `urlId` prop이 변경되고 위젯이 새 포스트의 스레드를 로드합니다. 이를 위해서는 `fastcomments-react` 4.1.4 이상이 필요합니다. 이전 버전을 업데이트하려면 프로젝트 채팅에서 Lovable에게 `fastcomments-react`를 최신 버전으로 업데이트해 달라고 요청하세요.

미리보기와 배포된 앱은 동일한 `urlId` 값을 사용하므로, 미리보기에서 작성된 댓글도 배포된 앱에 표시됩니다.