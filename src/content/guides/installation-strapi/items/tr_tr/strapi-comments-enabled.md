İçerik türündeki bir Boolean alanı, editörlerin tekil girdiler için yorumları kapatmasına olanak tanır. Frontend alanı okur ve widget'ı yalnızca yorumlar etkinleştirildiğinde render eder.

#### Alanı Content-Type Builder'da Ekleyin

Content-Type Builder yalnızca Strapi geliştirme modunda çalışırken kullanılabilir.

1. Content-Type Builder'ı açın ve koleksiyon türünü seçin, örneğin Article.
2. Add another field'a tıklayın ve Boolean'ı seçin.
3. Ad olarak `commentsEnabled` girin. Gelişmiş ayarlarda varsayılan değeri `true` olarak ayarlayın.
4. Finish'e tıklayın, ardından Save'e tıklayın.

Content-Type Builder, alanı içerik türünün `schema.json` dosyasına yazar, örneğin `src/api/article/content-types/article/schema.json`. Öznitelik doğrudan bu dosyaya da eklenebilir:

[inline-code-attrs-start title = 'schema.json özniteliği'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Alanı Frontend'de Kontrol Edin

REST API, alanı girdinin diğer alanlarıyla birlikte döndürür. Adım 2'deki Next.js sayfasında, `FastComments` bileşenini yalnızca alan `false` olmadığında render edin:

[inline-code-attrs-start title = 'Koşullu Render'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

FastComments'a giriş yaptıysanız, yukarıdaki snippet kiracı kimliğinizi (tenant ID) içerir. Aksi takdirde, `demo` yerine kiracı kimliğinizi yazın.

Kontrol `!== false` kullanır, böylece alan için bir değeri olmayan girdiler (örneğin, alan eklenmeden önce oluşturulan girdiler) yine de yorumları gösterir.

Widget'ı gizlemek, girdinin mevcut yorumlarını silmez. Alan tekrar `true` olarak ayarlandığında tekrar gösterilirler.