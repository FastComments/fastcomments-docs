За да позволите на редакторите да включват и изключват коментари за отделни записи, добавете булево поле към типа съдържание и го проверявайте във frontend частта преди изобразяване на уиджета.

#### Добавяне на полето към модела на съдържанието

1. В уеб приложението Contentful отидете на раздела Content model и отворете типа съдържание, например Blog Post.
2. Кликнете Add field и изберете Boolean.
3. Въведете `Comments Enabled` като име и проверете дали ID на полето е `commentsEnabled`.
4. Кликнете Add and configure. По желание задайте стойност по подразбиране в раздела Default value. Contentful прилага стойностите по подразбиране към записите при тяхното създаване.
5. Кликнете Confirm, след което кликнете Save, за да запазите типа съдържание.

#### Проверка на полето във frontend частта

Следната версия на Next.js страницата изобразява уиджета, освен ако полето `commentsEnabled` на записа не е `false`. Записите, създадени преди съществуването на полето и без стойност за него, показват коментари.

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

Ако сте влезли във FastComments, горният фрагмент съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

За да показвате коментари само на записи, при които редакторът е задал полето на `true`, използвайте `post.fields.commentsEnabled === true` вместо това.

Скриването на уиджета не изтрива коментарите на записа. Когато полето бъде върнато обратно, съществуващата нишка се показва отново, тъй като все още се съхранява под ID на записа.

За да позволите четенето на съществуващи коментари, като същевременно предотвратите нови, запазете уиджета и подайте `readonly={true}` на компонента вместо да го скриете. Вижте [Предотвратяване на нови отговори и деактивиране на гласувания](/guide-customizations-and-configuration.html#readonly).