İstediğinize ve bunları bir tarayıcıdan, sunucudan veya API SDK kullanarak almak isteyip istemediğinize bağlı olarak, sayıları almak için birkaç uç nokta vardır.

## Herkese Açık Yorum Sayıları

Herkese açık yorum sayılarını yukarıdaki widget'ları veya kullandıkları API'leri kullanarak alabilirsiniz. Bu API'ler 2019'dan beri değişmeden kalmıştır ve asla değişmeyecektir.

[inline-code-attrs-start title = 'Tekil Sayı Uç Noktası'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

Bu, şuna benzer bir yapı döndürecektir:

[inline-code-attrs-start title = 'Tekil Sayı Uç Noktası Yanıtı'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

`postfix` özelliği her zaman dahil edilir.

[inline-code-attrs-start title = 'Toplu Sayı Uç Noktası'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

Bu, şuna benzer bir yapı döndürecektir:

[inline-code-attrs-start title = 'Toplu Sayı Uç Noktası Yanıtı'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

`counts` nesnesi yalnızca sayısı olan sayfalar için doldurulur, bu nedenle `counts` içinde eksik olan bir `urlId`'yi sıfır yorum olarak ele alın. `counts` içindeki her anahtar, gönderdiğiniz haliyle tam olarak `urlId`'dir. `translations` haritası, widget tarafından kullanıldığı için her zaman mevcuttur.

Çağrı başına en fazla 2.000 `urlIds` talep edebilirsiniz. Daha fazlasını içeren istekler `too-many-ids` koduyla bir `422` döndürür. Daha fazla sayfa için sayıları almak üzere bunları birkaç çağrıya bölün.

Toplu uç nokta, bir makale dizini veya kategori sayfası gibi bir sayfa listesi için sayıları göstermenin en iyi yoludur. Tek bir çağrı, tarayıcıdan veya sunucunuzdan, listenin tamamını kapsar. API anahtarı gerekmez.

### Krediler

Herkese açık sayı uç noktalarına yapılan her çağrı bir Small Widget Kredisi kullanır ve API kredisi kullanmaz. Toplu bir çağrı, kaç `urlIds` içerdiğine bakılmaksızın bir kredi kullanır, böylece 50 makalelik bir liste için sayıları tek bir toplu çağrıda almak 50 yerine 1 krediye mal olur.

### Herkese Açık Uç Nokta Davranışı / Önbellekleme

Herkese açık uç noktalar, trafik artışlarını yönetmek için 60 saniyelik bir önbellekleme mekanizmasına sahiptir. Dahili olarak bu, sunucuda bellek içi iş parçacığı başına bir LRU önbelleğidir, bu nedenle insanlar çok fazla yorum bıraktığında sayıların hafifçe değiştiğini (geçici olarak yükselip sonra geri düşmesini) görebilirsiniz.

Herkese açık uç noktalar her zaman kök yorum sayısını değil, *toplam* yorum sayısını döndürür.

### Sunucu Tarafı API'leri / SDK

Yorumları sunucunuzdan almanın yolu, [Pages API](/guide-api.html#page-structure)'i çağırmak ve toplam yorum sayısını ve kök yorum sayısını içeren sayfa nesnesini almaktır. API isteğini manuel olarak oluşturmadan bu API'yi çağırmanıza olanak tanıyan ve tipli dönüş değerleri sağlayan SDK'lar sunuyoruz.

`GET /api/v1/pages/by-url-id` tek bir sayfa döndürür. `GET /api/v1/pages` hesabınızdaki her sayfayı tek bir yanıtta, sayfalama olmadan döndürür, bu nedenle çok sayıda sayfası olan bir sitede ara sıra tam senkronizasyon için tasarlanmıştır, sayıları görüntülemek için değil. Aynı anda birçok sayfa için sayıları göstermek için yukarıdaki toplu sayı uç noktasını kullanın.