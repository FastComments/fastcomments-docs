플러그인의 **Sync and Notifications** 탭은 FastComments를 아티클과 최신 상태로 동기화하고, 새 댓글이 달리면 작성자에게 이메일을 보냅니다. 두 기능 모두 API Secret이 필요합니다.

<div class="screenshot white-bg">
    <div class="title">Sync and Notifications 설정</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Sync and Notifications 설정" />
</div>

## 페이지 동기화

**Sync Pages**가 켜져 있을 때(기본값), 아티클을 저장하면 FastComments에서 해당 아티클의 제목과 URL이 업데이트되므로, 검수 대시보드와 Recent Discussions 및 Top Pages 모듈에 현재 제목이 표시됩니다. 아티클을 휴지통에서 비워 삭제하면 FastComments에서도 해당 아티클의 댓글이 삭제됩니다. 다른 아티클이 Thread Identifier를 통해 계속 사용 중인 스레드는 삭제되지 않습니다.

## 작성자 이메일

**Email Authors**가 켜져 있으면, 아티클에 대한 새 댓글이 승인될 때 플러그인이 해당 아티클의 작성자에게 이메일을 보냅니다. Joomla의 메일 설정을 사용합니다. 플러그인은 FastComments 웹훅을 통해 댓글을 수신합니다:

1. FastComments 계정에서 [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks)로 이동합니다.
2. 다음 URL로 새 댓글 및 업데이트된 댓글에 대한 웹훅을 추가하고, `example.com`을 사이트 주소로 바꿉니다:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

플러그인은 각 요청의 HMAC 서명을 API Secret으로 검증하며, 서명되지 않은 요청은 HTTP 403으로 거부합니다.

각 댓글은 최대 한 번의 이메일을 보냅니다. 검수 대기 중인 댓글은 승인될 때 이메일을 보내며, 이는 게시 후 하루 이내에 승인되는 경우에 해당합니다. 스팸 및 아티클 작성자 본인의 댓글은 이메일을 보내지 않습니다.