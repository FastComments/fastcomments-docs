**Sync and Notifications** картица додатка одржава FastComments ажурираним са вашим чланцима и обавештава ауторе о новим коментарима. Обе функције захтевају API Secret.

<div class="screenshot white-bg">
    <div class="title">Подешавања синхронизације и обавештења</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Подешавања синхронизације и обавештења" />
</div>

## Синхронизација страница

Када је **Sync Pages** укључено (подразумевано), чување чланка ажурира његов наслов и URL у FastComments, тако да контролна табла за модерацију и модули Recent Discussions и Top Pages приказују тренутни наслов. Брисање чланка, тако што га испразните из корпе за отпатке, брише његове коментаре у FastComments. Нит коју други чланак још увек користи преко Thread Identifier-а се не брише.

## Имејлови за ауторе

Када је **Email Authors** укључено, додатак шаље имејл аутору чланка када се одобри нови коментар на том чланку. Користи Joomla подешавања поште. Додатак прима коментаре преко FastComments webhook-а:

1. У свом FastComments налогу, идите на [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Додајте webhook за нове и ажуриране коментаре са овим URL-ом, заменивши `example.com` адресом вашег сајта:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

Додатак проверава HMAC потпис сваког захтева помоћу вашег API Secret-а и одбија непотписане захтеве са HTTP 403.

Сваки коментар шаље највише један имејл. Коментар задржан за модерацију шаље свој имејл када буде одобрен, ако се то догоди у року од једног дана од објављивања. Спам и коментари аутора чланка не покрећу имејл.