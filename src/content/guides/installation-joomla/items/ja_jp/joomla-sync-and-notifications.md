このプラグインの **Sync and Notifications** タブは、FastComments を記事と同期させた状態に保ち、新しいコメントについて記事の著者にメールで通知します。どちらの機能も API Secret が必要です。

<div class="screenshot white-bg">
    <div class="title">Sync and Notifications 設定</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Sync and Notifications 設定" />
</div>

## ページの同期

**Sync Pages** が有効(デフォルト)の場合、記事を保存すると FastComments 内のタイトルと URL が更新されるため、モデレーションダッシュボードや Recent Discussions、Top Pages モジュールに最新のタイトルが表示されます。記事をゴミ箱から空にして削除すると、FastComments 内のその記事のコメントも削除されます。ただし、Thread Identifier を通じて他の記事がまだ使用しているスレッドは削除されません。

## 著者へのメール通知

**Email Authors** が有効な場合、記事に新しいコメントが承認されると、プラグインがその記事の著者にメールを送信します。Joomla のメール設定が使用されます。プラグインは FastComments の Webhook を通じてコメントを受け取ります:

1. FastComments アカウントで、[Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks) に移動します。
2. 新規および更新されたコメント用の Webhook を以下の URL で追加します。`example.com` はお使いのサイトのアドレスに置き換えてください:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

プラグインは各リクエストの HMAC 署名を API Secret で検証し、署名のないリクエストは HTTP 403 で拒否します。

各コメントについて送信されるメールは最大 1 通です。モデレーション保留中のコメントは、投稿から 1 日以内に承認された場合に、承認時点でメールが送信されます。スパムや記事の著者自身によるコメントについては、メールは送信されません。