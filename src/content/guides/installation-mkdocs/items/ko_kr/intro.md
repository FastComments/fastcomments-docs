이 가이드는 MkDocs로 구축된 문서 사이트에 FastComments 실시간 댓글 위젯을 추가하는 방법을 설명합니다.

MkDocs에는 댓글 시스템이 포함되어 있지 않습니다. 위젯은 `theme.custom_dir` 설정을 통해 추가되며, 이 설정은 프로젝트 내 폴더에서 개별 테마 템플릿을 재정의합니다. 설치된 테마 자체는 수정하지 않습니다.

`mkdocs.yml`에 설정된 테마에 따라 지침이 달라집니다:

- Material for MkDocs 테마(`name: material`)의 경우, [1단계: 재정의 폴더 구성](#mkdocs-material-step-1)부터 시작하세요.
- MkDocs에 포함된 테마(`name: mkdocs` 및 `name: readthedocs`)의 경우, [mkdocs 및 readthedocs 테마에 댓글 추가](#mkdocs-built-in-themes)를 참조하세요.

Material for MkDocs의 유지 관리자는 해당 테마가 2027년 5월 5일에 지원 종료될 것이라고 발표했습니다([예정된 변경 사항](https://zensical.org/upcoming-changes/#material-for-mkdocs)). 이 가이드의 단계는 버전 9에 적용됩니다.

이 가이드를 따르려면 FastComments 계정이 필요합니다. [여기에서 계정을 만들 수 있습니다.](https://fastcomments.com/auth/tenant-signup?packageId=flex)