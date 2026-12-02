Да бисте уредницима омогућили да укључују или искључују коментаре за појединачне уносе, додајте Boolean поље у тип садржаја и проверите га у frontend-у пре приказивања виџета.

#### Додавање поља у модел садржаја

1. у Contentful веб апликацији, идите на картицу Content model и отворите тип садржаја, на пример Blog Post.
2. Кликните Add field и изаберите Boolean.
3. Унесите `Comments Enabled` као назив и проверите да је ID поља `commentsEnabled`.
4. Кликните Add and configure. Опционо, поставите подразумевану вредност на картици Default value. Contentful примењује подразумеване вредности на уносе приликом њиховог креирања.
5. Кликните Confirm, а затим Save да сачувате тип садржаја.

#### Провера поља у frontend-у

Следећа верзија Next.js странице приказује виџет осим ако поље `commentsEnabled` уноса није `false`. Уноси који су креирани пре него што је поље постојало, а немају вредност за њега, приказују коментаре.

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

Ако сте пријављени на FastComments, горњи исечак садржи ваш tenant ID. У супротном, замените `demo` својим tenant ID-јем.

Да бисте приказали коментаре само на уносима где је уредник поставио поље на `true`, користите `post.fields.commentsEnabled === true` уместо тога.

Сакривање виџета не брише коментаре уноса. Када се поље врати на претходну вредност, постојећа нит се поново приказује јер је и даље складиштена под ID-јем уноса.

Да бисте омогућили читање постојећих коментара док спречавате нове, задржите виџет и проследите `readonly={true}` компоненти уместо да га сакријете. Погледајте [Спречавање нових одговора и онемогућавање гласања](/guide-customizations-and-configuration.html#readonly).