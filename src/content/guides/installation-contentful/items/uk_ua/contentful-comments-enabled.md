Щоб дозволити редакторам вмикати або вимикати коментарі для окремих записів, додайте логічне (Boolean) поле до типу контенту та перевіряйте його у фронтенді перед рендерингом віджета.

#### Додайте поле до моделі контенту

1. У вебзастосунку Contentful перейдіть на вкладку Content model і відкрийте тип контенту, наприклад Blog Post.
2. Натисніть Add field і виберіть Boolean.
3. Введіть `Comments Enabled` як назву та перевірте, що ідентифікатор поля — `commentsEnabled`.
4. Натисніть Add and configure. За бажанням встановіть значення за замовчуванням на вкладці Default value. Contentful застосовує значення за замовчуванням до записів під час їх створення.
5. Натисніть Confirm, а потім Save, щоб зберегти тип контенту.

#### Перевірте поле у фронтенді

Наведена нижче версія сторінки Next.js рендерить віджет, якщо поле `commentsEnabled` запису не дорівнює `false`. Для записів, створених до появи цього поля і які не мають для нього значення, коментарі відображаються.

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

Якщо ви увійшли у FastComments, наведений вище фрагмент містить ваш ідентифікатор орендаря (tenant ID). В іншому випадку замініть `demo` на ваш ідентифікатор орендаря.

Щоб показувати коментарі лише для записів, де редактор встановив поле у значення `true`, використовуйте `post.fields.commentsEnabled === true` замість цього.

Приховування віджета не видаляє коментарі запису. Коли поле змінюється назад, наявна гілка знову відображається, оскільки вона все ще зберігається під ідентифікатором запису.

Щоб дозволити читання наявних коментарів, запобігаючи новим, залиште віджет і передайте `readonly={true}` компоненту замість його приховування. Дивіться [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly).