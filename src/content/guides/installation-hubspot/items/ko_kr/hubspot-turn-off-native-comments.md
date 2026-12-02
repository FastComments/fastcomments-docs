HubSpot 블로그 댓글은 블로그 설정에서 블로그별로 활성화하거나 비활성화합니다. FastComments를 추가하기 전에 댓글을 끄세요. 그렇지 않으면 게시물에 두 개의 댓글 폼이 표시됩니다.

1. HubSpot 계정에서 상단 탐색 모음의 설정 아이콘을 클릭합니다.
2. 왼쪽 사이드바에서 `Content` > `Blog`로 이동합니다.
3. 계정에 블로그가 두 개 이상 있는 경우 `Current view` 드롭다운 메뉴에서 블로그를 선택합니다.
4. `Comments` 탭을 클릭합니다.
5. `Turn on commenting` 스위치를 끕니다.
6. `Save`를 클릭합니다.

블로그 설정을 편집하려면 HubSpot에서 Website settings 권한이 필요합니다.

HubSpot 블로그 게시물 템플릿은 `{% if group.allow_comments %}` 블록 안에 기본 댓글 모듈을 출력하므로, 블로그에 대해 댓글 기능을 끄면 기본 댓글 폼은 더 이상 렌더링되지 않습니다.