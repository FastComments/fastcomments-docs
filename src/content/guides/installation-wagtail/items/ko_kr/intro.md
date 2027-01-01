이 가이드는 FastComments 실시간 댓글 위젯을 Wagtail 사이트에 추가하는 방법을 설명합니다. 위젯 코드는 페이지 템플릿들이 포함하는 Django 템플릿에 배치되므로, 각 Wagtail 페이지는 자체 댓글 스레드를 갖게 됩니다.

Wagtail에 포함된 댓글 기능은 관리자 영역에서 작업하는 편집자를 위한 것으로, 공개 사이트에는 댓글을 추가하지 않습니다. [Wagtail Admin Comments](#wagtail-admin-comments)를 참조하세요.

설치에는 프로젝트의 템플릿에 대한 접근 권한이 필요합니다. 선택적인 페이지별 설정은 페이지 모델 변경과 데이터베이스 마이그레이션도 필요로 합니다.

이 가이드에는 FastComments 계정이 필요합니다. [여기서 계정을 만들 수 있습니다.](https://fastcomments.com/auth/tenant-signup?packageId=flex)