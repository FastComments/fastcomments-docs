Ziyaretçi defteri, ziyaretçilerin imzaladığı tek bir yorum dizisi içeren bir sayfadır. Neocities'te FastComments widget'ını içeren ayrı bir HTML dosyasıdır.

1. Neocities [Dashboard](https://neocities.org/dashboard) sayfasında `New File` düğmesine tıklayın.
2. `guestbook.html` girin ve `Create` düğmesine tıklayın.
3. `guestbook.html` üzerine gelin ve `Edit` düğmesine tıklayın.
4. Dosyanın içeriğini aşağıdaki sayfayla değiştirin.
5. `Save` düğmesine tıklayın.

[inline-code-attrs-start title = 'Neocities Ziyaretçi Defteri Sayfası'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Guestbook</title>
</head>
<body>
    <h1>Guestbook</h1>
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: 'guestbook',
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

Sayfa sitede `/guestbook` adresinde yayınlanır. Diğer sayfalardan buna bağlantı verin, örneğin `<a href="/guestbook">Guestbook</a>` ile.

Kod üç seçenek ayarlar:

- `urlId: 'guestbook'` dizgeye sabit bir tanımlayıcı verir. Dosya yeniden adlandırılırsa veya taşınırsa girdiler ziyaretçi defterine bağlı kalır.
- `defaultSortDirection: 'NF'` en yeni girdileri önce gösterir.
- `showLiveRightAway: true` ziyaretçiler imzaladıkça yeni girdileri sayfaya ekler. Bu olmadan, yeni girdiler "Show 2 New Comments" gibi bir düğmenin arkasında bekletilir. Bkz. [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away).

Ziyaretçi defterini mevcut bir sayfaya eklemek için yalnızca `<div>` ve iki `<script>` etiketini o sayfaya yapıştırın.

Girdiler, FastComments panelinin [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) sayfasından yönetilir. Yeni girdileri onaylanana kadar bekletmek için bkz. [How Approvals Work](/guide-moderation.html#moderation-approvals).

[Modern Guestbook](https://fastcomments.com/modern-guestbook) sayfası, FastComments ziyaretçi defterinin neler sağladığını açıklar ve diğer web sitesi platformları için aynı kodu gösterir.