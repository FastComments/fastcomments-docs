FastComments Joomla 확장은 Joomla 아티클에 실시간 댓글, 라이브 채팅, 협업 채팅 및 이미지 채팅을 추가합니다. Joomla 4.4, 5, 6과 호환됩니다. K2 항목에 댓글을 추가하는 것을 포함한 Joomla 3 사이트의 경우 [Joomla 3 and K2](#joomla-3-and-k2)를 참조하세요.

이 확장은 다음을 설치하는 단일 패키지입니다:

- **Content - FastComments**: 아티클에 댓글 위젯을 추가하고 아티클 목록에 댓글 수를 표시하는 플러그인
- **FastComments - Widget**: 모든 페이지에 댓글, 라이브 채팅, 협업 채팅 또는 이미지 채팅을 배치하는 모듈
- **FastComments - Recent Comments**, **Recent Discussions** 및 **Top Pages** 모듈
- 플러그인과 모듈이 사용하는 공유 라이브러리

<div class="screenshot white-bg">
    <div class="title">Joomla 아티클 아래의 댓글</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Joomla 아티클 아래의 댓글" />
</div>

## 패키지 설치

1. [최신 릴리스](https://github.com/FastComments/fastcomments-joomla/releases/latest)에서 `pkg_fastcomments-<version>.zip`을 다운로드합니다. 설치할 수 없는 "Source code" 아카이브가 아닌 패키지 ZIP을 사용하세요.
2. Joomla 관리자에서 `System > Install > Extensions`로 이동합니다.
3. `Upload Package File` 탭에서 ZIP 파일을 드롭합니다.

설치 프로그램은 Joomla 및 PHP 버전을 확인하고, 패키지의 모든 구성 요소를 설치하며, 플러그인을 활성화합니다. 확인 메시지는 플러그인 설정으로 연결됩니다.

## 업데이트

패키지는 FastComments 업데이트 서버를 등록합니다. 새 버전은 `System > Update > Extensions` 아래에 표시되며 다른 Joomla 업데이트와 마찬가지로 설치됩니다. 설정은 업데이트 후에도 유지됩니다.

<sup>참고!</sup> 이 확장은 Joomla 코어에만 의존합니다. 설치해야 할 다른 확장이나 라이브러리는 없습니다.