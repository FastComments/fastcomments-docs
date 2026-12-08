패키지는 네 가지 모듈 유형을 설치합니다. Joomla는 직접 설정하기 전까지는 어떤 페이지에도 배치하지 않습니다.

| 모듈 | 설명 |
|---|---|
| **FastComments - Widget** | 모든 페이지에 댓글, 라이브 채팅, 협업 채팅 또는 이미지 채팅. |
| **FastComments - Recent Comments** | 사이트 전체의 최신 댓글. |
| **FastComments - Recent Discussions** | 최근 토론 활동이 있는 페이지. |
| **FastComments - Top Pages** | 댓글이 가장 많은 페이지. |

## 모듈 추가하기

1. `Content > Site Modules`로 이동하여 `New`를 클릭합니다.
2. `FastComments - ...` 모듈 중 하나를 선택합니다.
3. 사이드바와 같은 템플릿 위치를 선택합니다.
4. **Menu Assignment**와 **Access**를 사용하여 표시할 페이지와 표시 대상을 지정합니다.
5. 저장합니다.

모듈은 플러그인의 Tenant ID, 지역 및 SSO 설정을 사용합니다. Recent Comments, Recent Discussions, Top Pages는 자체 Tenant ID를 설정할 수 있으며, Recent Comments와 Recent Discussions는 표시할 항목 수(1~50)를 설정합니다. Advanced 탭에는 코어 모듈의 Layout, Module Class, Caching 옵션이 있습니다.

<div class="screenshot white-bg">
    <div class="title">사이드바의 최신 댓글</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="사이드바의 최신 댓글" />
</div>

## 위젯 모듈

<div class="screenshot white-bg">
    <div class="title">사이트 전체 라이브 채팅으로 설정된 위젯 모듈</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="사이트 전체 라이브 채팅으로 설정된 위젯 모듈" />
</div>

| 설정 | 설명 |
|---|---|
| **Widget** | 댓글, 라이브 채팅, 협업 채팅, 협업 채팅 + 댓글 또는 이미지 채팅. |
| **Thread Identifier** | 비워 두면 각 페이지에 자체 스레드가 생성됩니다: 아티클 페이지는 아티클의 스레드를 사용하고, 다른 페이지는 해당 URL을 사용합니다. 값을 지정하면 모듈이 표시되는 모든 페이지가 해당 스레드를 공유합니다. 예를 들어 사이트 전체 라이브 채팅을 위해 `site-chat`을 지정할 수 있습니다. |
| **Content Selector** | 협업 채팅 및 이미지 채팅의 경우, 연결할 요소의 CSS 선택자입니다. |

위젯 모듈은 연락처 페이지, 카테고리 페이지, 서드파티 컴포넌트 등 플러그인이 다루지 않는 페이지에 FastComments를 배치합니다. 아티클 페이지에서는 플러그인의 댓글 옆에 라이브 채팅과 같은 다른 위젯을 아티클의 스레드에 추가할 수 있습니다. 동일한 스레드에 대해 페이지에 이미 표시된 위젯을 반복하지 않으므로, 플러그인이 댓글을 표시하는 아티클에 Comments 모듈을 배치하면 아무것도 렌더링되지 않습니다.