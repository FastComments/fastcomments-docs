Lovable에서 프로젝트를 열고 프로젝트 채팅에 다음 메시지를 보내세요. 보내기 전에 다음 내용을 수정하세요:

- `demo`를 귀하의 테넌트 ID로 교체하세요. 테넌트 ID는 [FastComments 계정의 코드 스니펫](https://fastcomments.com/auth/my-account/get-acct-code)에서 확인할 수 있습니다.
- `https://example.com`을 게시된 앱의 주소로 교체하세요.
- "blog post page"를 댓글이 표시되어야 하는 페이지로 교체하세요.

[inline-code-attrs-start title = 'Lovable 프로젝트 채팅용 프롬프트'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable이 프로젝트의 의존성에 패키지를 추가하고 컴포넌트를 작성합니다.

프로젝트에 이미 Lovable이 생성한 댓글 섹션이 있는 경우, 프로젝트 채팅에서 Lovable에게 해당 섹션을 제거하도록 요청하세요. 그래야 페이지에 댓글 섹션이 두 개 표시되지 않습니다.