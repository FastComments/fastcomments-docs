Editörlerin tek tek girdiler için yorumları açıp kapatmasına izin vermek için içerik türüne bir Boolean alanı ekleyin ve widget'ı render etmeden önce frontend'de kontrol edin.

#### Alanı İçerik Modeline Ekleyin

1. Contentful web uygulamasında Content model sekmesine gidin ve içerik türünü açın, örneğin Blog Post.
2. Add field'a tıklayın ve Boolean seçin.
3. `Comments Enabled` adını girin ve alan kimliğinin `commentsEnabled` olduğunu kontrol edin.
4. Add and configure'a tıklayın. İsteğe bağlı olarak, Default value sekmesinde bir varsayılan değer ayarlayın. Contentful, varsayılan değerleri girdiler oluşturulduğunda uygular.
5. Confirm'a tıklayın, ardından içerik türünü kaydetmek için Save'e tıklayın.

#### Alanı Frontend'de Kontrol Edin

Next.js sayfasının aşağıdaki sürümü, girdinin `commentsEnabled` alanı `false` olmadığı sürece widget'ı render eder. Alan mevcut olmadan önce oluşturulmuş ve bu alan için değeri olmayan girdiler yorumları gösterir.

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

FastComments'e giriş yaptıysanız, yukarıdaki kod parçacığı kiracı kimliğinizi (tenant ID) içerir. Aksi takdirde, `demo` yerine kiracı kimliğinizi yazın.

Yorumları yalnızca bir editörün alanı `true` olarak ayarladığı girdilerde göstermek için, bunun yerine `post.fields.commentsEnabled === true` kullanın.

Widget'ı gizlemek, girdinin yorumlarını silmez. Alan geri değiştirildiğinde, mevcut yazışma girdi kimliği altında saklanmaya devam ettiği için yeniden gösterilir.

Mevcut yorumların okunmasına izin verirken yenilerinin engellenmesini istiyorsanız, widget'ı gizlemek yerine bileşene `readonly={true}` geçirin. Bkz. [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly).