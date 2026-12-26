FastComments 설정이 완료되면, 댓글은 더 이상 WordPress로 제출되지 않습니다. 위젯은 방문자의 브라우저에서 각 댓글을 FastComments로 전송하며, FastComments는 댓글이 표시되기 전에 스팸 여부를 검사합니다.

#### WordPress 기본 댓글 엔드포인트

플러그인은 WordPress로 댓글을 제출하는 두 가지 기본 방식을 차단합니다. `wp-comments-post.php`로의 요청과 WordPress REST API를 통한 댓글 생성은 `403` 응답으로 거부됩니다. 이러한 엔드포인트에 직접 게시하는 봇은 더 이상 `wp_comments` 테이블에 행을 추가하지 않습니다.

Akismet처럼 WordPress 기본 댓글 폼을 필터링하는 스팸 플러그인은 FastComments를 통해 게시된 댓글을 검사하지 않습니다. 대신 스팸 필터링은 FastComments가 수행합니다.

#### WordPress에서 가져온 댓글

설정 중 가져오기 과정은 각 댓글이 WordPress에서 가졌던 상태를 유지합니다:

- WordPress에서 스팸으로 표시된 댓글은 스팸으로 가져와 숨겨진 상태로 유지됩니다.
- 검토 대기 중인 댓글은 승인되지 않은 상태로 가져와 숨겨진 상태로 유지됩니다.
- 휴지통에 있는 댓글은 가져오지 않습니다.

#### 스팸 감지

스팸 감지는 기본적으로 활성화되어 있으며, 댓글이 게시될 때 실행됩니다. 스팸으로 감지된 댓글은 관리자가 `Not Spam`으로 표시할 때까지 숨겨집니다. 관리자 및 중재자의 댓글은 검사하지 않습니다.

감지기는 중재를 통해 학습합니다. 댓글을 `Spam`으로 표시하거나, 감지된 댓글을 `Not Spam`으로 표시하면 학습됩니다. `Spam Filter` 설정에서 사용할 감지기를 선택합니다:

- `Naïve Bayes (Shared)`: 모든 FastComments 계정에 의해 학습된 분류기입니다.
- `Naïve Bayes (Isolated)`: 귀하의 계정에서의 중재 작업만으로 학습된 분류기입니다.
- `LLM`: 대규모 언어 모델입니다. 이 옵션은 사용된 토큰 기준으로 과금되는 Flex와, 포함되어 제공되는 Unlimited에서 사용할 수 있습니다.

FastComments는 또한 사이트의 각 댓글 작성자에 대한 신뢰도(trust factor)를 유지합니다. 이는 댓글을 작성한 기간, 댓글 수, 댓글이 고정되었는지 여부 등의 요소를 기반으로 합니다. 신뢰도가 높은 댓글 작성자에게는 스팸 필터가 덜 엄격하게 적용됩니다.

감지기와 신뢰도에 대해서는 [스팸 감지](/guide-moderation.html#spam-detection)에서 설명합니다.

#### 스팸이 많은 경우의 설정

다음 설정은 [댓글 중재 설정](https://fastcomments.com/auth/my-account/moderate-comments/settings) 페이지에 있습니다:

- `Block Spam`은 스팸으로 보이는 댓글을 거부하고 댓글 작성자에게 수정을 요청합니다. 해당 댓글은 저장되지 않으며 중재 대기열에 들어가지 않습니다.
- `How to Handle Repeat Comments`는 반복 댓글을 허용하거나, 차단하거나, 스팸으로 표시하여 중재를 위해 보류할 수 있습니다.
- `Only Auto Approve Verified Comments`는 이메일 주소를 인증하지 않은 댓글 작성자의 댓글을 관리자가 승인할 때까지 숨깁니다.
- `Automatically Remove Unverified Comments`는 선택한 기간이 지나도 인증되지 않은 상태로 남아 있는 댓글을 삭제합니다. 관리자가 승인한 인증되지 않은 댓글은 유지됩니다.
- `Automatically Send Profane Comments to Spam`은 단어 블랙리스트와 일치하는 댓글을 일치 단어를 가리는 대신 숨기고 스팸으로 표시합니다.

#### 스팸과 페이지 캐시

댓글은 브라우저의 위젯에 의해 로드되며, WP Engine이 캐시하는 HTML의 일부가 아닙니다. 스팸으로 표시되거나 삭제된 댓글은 캐시를 지우지 않고도 페이지에서 사라집니다.