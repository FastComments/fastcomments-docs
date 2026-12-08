이 플러그인은 관리자 화면과 프론트 엔드의 아티클 편집기에 **FastComments** 탭을 추가합니다.

<div class="screenshot white-bg">
    <div class="title">아티클 편집기의 FastComments 탭</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="아티클 편집기의 FastComments 탭" />
</div>

| 설정 | 설명 |
|---|---|
| **Comments** | **Use plugin settings**는 플러그인의 카테고리 규칙을 적용합니다. **Show**와 **Hide**는 이 아티클에 대해 해당 규칙을 재정의합니다. |
| **Thread Identifier** | 비워 두면 `joomla-article-<id>`가 사용됩니다. 다른 값을 설정하면 다른 스레드를 사용합니다. |

사용자 지정 Thread Identifier는 두 가지 용도로 사용됩니다:

- **가져온 스레드 유지.** 아티클의 이전 URL과 같은 다른 식별자로 다른 시스템에서 댓글을 가져온 경우, 해당 식별자를 입력하면 가져온 댓글이 아티클에 표시됩니다.
- **아티클 간 스레드 공유.** 동일한 식별자를 가진 아티클은 동일한 댓글을 표시합니다. 그중 하나가 삭제되더라도 페이지 동기화는 공유 스레드를 그대로 유지합니다.