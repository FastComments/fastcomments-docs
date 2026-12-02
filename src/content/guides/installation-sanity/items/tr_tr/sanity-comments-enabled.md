Belge türündeki boolean bir alan, editörlerin tek tek belgeler için yorumları kapatmasına olanak tanır. Frontend alanı okur ve widget'ı yalnızca yorumlar etkinleştirildiğinde render eder.

#### Alanı Şemaya Ekleyin

Studio projenizde belge türünün şemasına bir `commentsEnabled` alanı ekleyin:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // title ve slug gibi mevcut alanlar
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue`, alanın eklenmesinden sonra Studio'da oluşturulan belgelerde alanı `true` olarak ayarlar. Mevcut belgeler, bir editör alanı ayarlayana kadar `commentsEnabled` anahtarını içermez ve GROQ eksik anahtar için `null` döndürür.

#### Alanı Frontend'de Kontrol Edin

Alanı GROQ projeksiyonuna ekleyin:

[inline-code-attrs-start title = 'GROQ Sorgusu'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

Adım 2'deki Next.js sayfasında, `FastComments` bileşenini yalnızca alan `false` olmadığında render edin:

[inline-code-attrs-start title = 'Koşullu Render'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

FastComments'a giriş yaptıysanız, yukarıdaki kod parçacığı tenant ID'nizi içerir. Aksi takdirde, `demo` yerine kendi tenant ID'nizi yazın.

Kontrol `!== false` kullanır, böylece alan için bir değere sahip olmayan belgelerde yorumlar yine gösterilir. Bunun yerine değere sahip olmayan belgelerde yorumları gizlemek için `post.commentsEnabled === true` kullanın.

Widget'ı gizlemek, belgenin mevcut yorumlarını silmez. Alan tekrar `true` olarak ayarlandığında yeniden gösterilirler.