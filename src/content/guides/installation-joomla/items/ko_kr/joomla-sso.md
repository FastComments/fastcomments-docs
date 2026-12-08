SSO(싱글 사인온)를 사용하면 Joomla 사이트에 로그인한 사용자가 자신의 Joomla 계정으로 댓글을 작성합니다. 별도의 계정을 만들 필요가 없고 사용자 동기화도 실행할 필요가 없습니다. 설정은 플러그인의 **Single Sign-On** 탭에 있습니다.

<div class="screenshot white-bg">
    <div class="title">싱글 사인온 설정</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="싱글 사인온 설정" />
</div>

## SSO 모드

### None

기본값입니다. 방문자는 게스트로 또는 FastComments 계정으로 댓글을 작성합니다.

### Secure

[HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC)을 사용하여 API Secret으로 각 사용자의 신원에 서명하므로 FastComments가 이를 검증할 수 있습니다. 방문자가 다른 사용자로 댓글을 작성하는 것을 막을 수 있는 유일한 모드이며, API Secret이 설정되면 이 모드가 권장됩니다. API Secret이 입력되기 전까지는 Secure 모드가 None처럼 동작하므로, 위젯이 로그인한 사용자에게 다시 로그인을 요구하지 않습니다.

### Simple

서명 없이 사용자의 이름, 이메일, 아바타를 FastComments에 전달합니다. API Secret이 필요하지 않습니다.

## 기타 설정

| 설정 | 설명 |
|---|---|
| **Commenter Name** | 댓글에 Joomla **Name** 또는 **Username**을 표시합니다. |
| **Gravatar Avatars** | 각 사용자의 Gravatar를 아바타로 사용합니다. Gravatar URL에는 사용자 이메일 주소의 해시가 포함됩니다. |

Joomla Super User는 관리자로 FastComments에 전달되므로 댓글 위젯에서 검토 작업을 할 수 있습니다. 위젯의 로그인 및 로그아웃 링크는 Joomla의 로그인 페이지와 로그아웃 작업으로 이동하며, 사용자를 다시 게시글로 돌려보냅니다.

<sup>(선택 사항)</sup> 관리자를 [Users & Administrators](https://fastcomments.com/auth/my-account/users)에, 검토자를 [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators)에 추가하면 해당 사용자에 대한 통계 추적이 활성화됩니다.

## 사용자 데이터 변경

사용자 데이터에 서명하기 전에 플러그인은 `onFastCommentsUserData` 이벤트를 디스패치합니다. 플러그인은 이 데이터를 변경할 수 있으며, 예를 들어 사용자 그룹에 대해 `displayLabel`을 추가하거나 `isModerator`를 설정할 수 있습니다. 이벤트의 인수는 `subject`(Joomla 사용자), `userData`, `mode`(`secure` 또는 `simple`)입니다. [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data)에 예제 플러그인이 있습니다.

SSO의 일반적인 작동 방식은 커스터마이징 문서의 [SSO 섹션](/guide-customizations-and-configuration.html#sso)을 참조하세요.