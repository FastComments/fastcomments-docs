#### 업데이트

플러그인은 저장소에서 해당 디렉터리를 교체하여 업데이트합니다. 새 브랜치에서:

[inline-code-attrs-start title = 'FastComments 플러그인 업데이트'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

첫 설치 때와 마찬가지로 브랜치를 푸시하고 풀 리퀘스트를 엽니다. 플러그인은 배포 후 첫 WordPress 요청 시 새 버전을 감지하고, 필요한 경우 데이터베이스 테이블을 업데이트합니다. FastComments와의 연결 및 플러그인 설정은 유지됩니다.

VIP Dashboard의 `Plugins` 패널에는 배포된 플러그인의 사용 가능한 업데이트가 표시됩니다([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### 제거

플러그인을 비활성화하면 WordPress 데이터베이스에서 연결 토큰이 제거되고 동기화 이벤트가 예약 해제됩니다. 이 코드는 `Plugins` 화면에서 플러그인이 비활성화될 때만 실행됩니다. `plugin-loader.php`에서 해당 줄을 제거하는 것만으로는 실행되지 않으며, 토큰과 예약된 이벤트가 데이터베이스에 그대로 남습니다.

코드로 활성화된 플러그인을 제거하려면:

1. `/client-mu-plugins/plugin-loader.php`에서 `wpcom_vip_load_plugin()` 줄을 제거하고 배포합니다. `plugins/fastcomments` 디렉터리는 유지합니다.
2. `Plugins` 화면에서 FastComments가 비활성 상태라면 `Activate`를 클릭한 후, `Deactivate`를 클릭합니다.
3. 저장소에서 `plugins/fastcomments` 디렉터리를 삭제하고 배포합니다.

WordPress로 동기화된 댓글은 WordPress 데이터베이스에 남아 있으며, 테마의 댓글 섹션이 다시 표시됩니다. FastComments 계정의 댓글은 삭제되지 않습니다. 제거하기 전에 최근 댓글을 WordPress로 복사하려면 먼저 `Manually Sync`를 실행하세요.