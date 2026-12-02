Her Sanity belgesinin bir `_id` değeri vardır ve belge oluşturulduktan sonra bu ID değiştirilemez. `_id` değerini FastComments thread ID olarak kullanmak, belgenin slug'ı, başlığı veya URL'si değiştiğinde yorumların belgeye bağlı kalmasını sağlar.

Frontend genellikle bir belgeyi slug'ına göre yükler. Bu kılavuzdaki örnekler, `slug` alanına sahip `post` adında bir belge türü kullanır. Bunları kendi belge türünüzün ve alanınızın adlarıyla değiştirin.

`@sanity/client` ile bir istemci oluşturun, örneğin `sanity/client.ts` içinde. Proje ID'sini ve dataset'i Sanity projenizin değerleriyle değiştirin:

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

Belgeyi slug ile sorgulayın ve `_id` değerini GROQ ile seçin:

[inline-code-attrs-start title = 'Slug ile Bir Yazı Getir'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id thread ID'sidir, örneğin "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Taslaklar ve Yayınlanmış `_id`

Sanity, yayınlanmamış bir taslağı ayrı bir belge olarak saklar; bu belgenin ID'si, yayınlanmış ID'nin başına `drafts.` öneki eklenmiş halidir, örneğin `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. Yayınlanmış belgenin `_id` değerinin öneki yoktur. Frontend, taslak ve yayınlanmış sayfanın aynı thread'i göstermesi için yayınlanmış `_id` değerini kullanmalıdır.

- API sürümü `2025-02-19` ve sonrasında, sorgular varsayılan olarak `published` perspektifini kullanır ve yalnızca yayınlanmış belgeleri döndürür, dolayısıyla `_id` öneksizdir.
- Önizlemeler için kullanılan `drafts` perspektifinde, `_id` yayınlanmış ID'dir ve taslak ID'si `_originalId` içinde bulunur.
- `2025-02-19` öncesi API sürümleri için varsayılan olan `raw` perspektifinde, kimlik doğrulamalı bir sorgu taslak belgeleri yayınlanmışlarla birlikte döndürebilir. `createClient` içinde `perspective: 'published'` değerini ayarlayın veya FastComments'e geçirmeden önce `_id` değerinden `drafts.` önekini kaldırın.