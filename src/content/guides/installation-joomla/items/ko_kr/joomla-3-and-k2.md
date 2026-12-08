Joomla 3.9 또는 3.10을 아직 사용하는 사이트는 별도의 패키지인 FastComments for Joomla 3을 사용합니다. 이 패키지는 Joomla 4.4 이상용 패키지와 동일한 기능, 설정 및 스레드 식별자를 가지며, K2 항목에서 K2 자체 댓글도 대체합니다.

Joomla 3.9 또는 3.10과 PHP 5.6 이상이 필요합니다. K2는 선택 사항입니다.

## Joomla 3 패키지 설치

1. [최신 Joomla 3 릴리스](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest)에서 `pkg_fastcomments-joomla3-<version>.zip`을 다운로드합니다.
2. Joomla 관리자에서 `Extensions > Manage > Install`로 이동하여 ZIP 파일을 업로드합니다.
3. 확인 메시지의 링크를 따라 **Content - FastComments** 설정으로 이동하여 Tenant ID를 입력하고 저장합니다.

이 패키지는 **Content - FastComments** 플러그인, **K2 - FastComments** 플러그인, 그리고 동일한 네 개의 모듈을 설치합니다. 두 플러그인 모두 설치 시 활성화됩니다. 새 버전은 `Extensions > Manage > Update` 아래에 표시됩니다.

## K2 항목

K2가 설치되어 있으면 FastComments가 각 K2 항목에서 K2 자체 댓글 대신 표시되며, K2 목록에 댓글 수가 표시됩니다. K2 플러그인은 **Content - FastComments**의 설정을 사용하며, 각 카테고리와 항목에 대한 K2 자체의 **Comments** 옵션을 따릅니다. 댓글이 꺼진 항목에는 위젯과 댓글 수가 표시되지 않습니다. 페이지 동기화와 작성자 이메일은 K2 항목에서도 아티클과 동일하게 작동합니다.

**Content - FastComments**의 **K2** 탭에서 각 항목의 스레드 식별자를 설정합니다. 기본값인 **Item ID**는 `9263`과 같이 순수한 K2 항목 ID로 스레드 이름을 지정합니다. Disqus 및 JComments K2 플러그인도 동일한 식별자를 사용합니다. **k2-item-ID**는 대신 `k2-item-9263`으로 이름을 지정합니다.

## K2 댓글을 Disqus에서 이전

K2 항목에서 Disqus 플러그인을 사용했다면 **K2 Thread Identifier**를 **Item ID**로 유지하세요. 그런 다음 FastComments 계정의 [Import](https://fastcomments.com/auth/my-account/manage-data/import)에서 Disqus 내보내기를 가져오고 **Use Disqus Identifiers instead of page URLs**를 체크하세요. 그러면 각 K2 항목에 기존 Disqus 댓글이 표시됩니다.

## Joomla 4.4 이상으로 업그레이드

Joomla 3 패키지는 사이트 코어가 Joomla 4.4로 업그레이드된 후에도 계속 작동하며, 이후 Joomla는 `System > Update > Extensions`에서 Joomla 4.4 이상용 패키지를 제공합니다. 또한 [다운로드](https://github.com/FastComments/fastcomments-joomla/releases/latest)하여 Joomla 3 패키지 위에 설치할 수도 있습니다. 플러그인 설정은 유지되며, 아티클은 스레드 식별자와 댓글을 그대로 유지합니다.

<sup>참고!</sup> K2는 Joomla 3에서만 작동하므로, 업그레이드 전에 K2 항목을 Joomla 아티클과 같은 새로운 위치로 옮겨야 합니다. 항목을 옮긴 후에도 댓글을 유지하려면 새 아티클의 **Thread Identifier**를 해당 항목의 기존 식별자로 설정하세요.

소스 코드와 릴리스는 [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy)에서 확인할 수 있습니다.