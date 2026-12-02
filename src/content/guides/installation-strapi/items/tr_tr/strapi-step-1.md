Strapi 5'te bir belge, her yerel ayar (locale) için bir girişin taslak ve yayınlanmış sürümlerini gruplandırır ve REST API bir belgeyi `documentId` ile tanımlar. `documentId`'i FastComments iş parçacığı (thread) kimliği olarak kullanmak, girişin slug, başlık veya URL'si değiştiğinde yorumların girişe bağlı kalmasını sağlar.

Frontend genellikle bir girişi slug'ına göre yükler. Bu kılavuzdaki örnekler, çoğul API ID'si `articles` olan bir collection type ve bir `slug` alanı kullanır. Bunları kendi içerik türünüzün ve alanınızın adlarıyla değiştirin.

[inline-code-attrs-start title = 'Bir Girişi Slug ile Bulma'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

Yanıt, eşleşen girişleri `data` dizisinde içerir. Her giriş kendi `documentId` değerini içerir:

[inline-code-attrs-start title = 'Yanıt'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

İş parçacığı kimliği olarak `data[0].documentId` kullanın. Sayısal `id` değerini kullanmayın: Strapi 5'te aynı belgenin farklı yerel ayarları arasında bu değer farklıdır.

#### REST API'ye Erişim

İçerik türleri varsayılan olarak özeldir. Frontend'in girişleri okumasına izin vermek için aşağıdakilerden birini yapın:

- Yönetim panelinde, Users & Permissions eklentisi > Roles bölümünü açın, Public rolünü düzenleyin, içerik türü için `find` eylemini etkinleştirin ve Save'e tıklayın.
- Settings > Global settings > API Tokens bölümünde salt okunur (Read-only) bir token oluşturun ve bunu `Authorization: Bearer <token>` başlığında gönderin. Token'ı yalnızca sunucu tarafı kodundan gönderin, böylece tarayıcılara maruz kalmaz.

#### Yayınlanmış içerik ve yerel ayarlar

REST API, istek `status=draft` olarak ayarlanmadığı sürece belgelerin yayınlanmış sürümünü döndürür. `documentId`, taslak ve yayınlanmış sürüm için aynıdır.

Bir belgenin tüm yerel ayarları tek bir `documentId` paylaşır, böylece bir girişin her yerel ayarı aynı yorum iş parçacığını gösterir. Her yerel ayar için ayrı bir iş parçacığı tutmak için iki değeri birleştirin, örneğin `documentId + '-' + locale`.

#### Strapi 4

Strapi 4'te REST API yanıtı `documentId` içermez. Her girişin sayısal bir `id` değeri vardır ve alanları `attributes` altında iç içe geçmiştir. İş parçacığı kimliği olarak `data[0].id` kullanın ve alanları `data[0].attributes` üzerinden okuyun.