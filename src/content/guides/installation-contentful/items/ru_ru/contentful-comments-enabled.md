Чтобы редакторы могли включать и выключать комментарии для отдельных записей, добавьте логическое (Boolean) поле в тип контента и проверяйте его во фронтенде перед отрисовкой виджета.

#### Добавьте поле в модель контента

1. В веб-приложении Contentful перейдите на вкладку Content model и откройте тип контента, например Blog Post.
2. Нажмите Add field и выберите Boolean.
3. Введите `Comments Enabled` в качестве имени и убедитесь, что ID поля — `commentsEnabled`.
4. Нажмите Add and configure. При желании задайте значение по умолчанию на вкладке Default value. Contentful применяет значения по умолчанию к записям при их создании.
5. Нажмите Confirm, затем Save, чтобы сохранить тип контента.

#### Проверьте поле во фронтенде

Следующая версия страницы Next.js отрисовывает виджет, если только поле `commentsEnabled` записи не равно `false`. Для записей, созданных до появления поля и не имеющих его значения, комментарии отображаются.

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

Если вы вошли в FastComments, приведённый выше фрагмент кода содержит ваш tenant ID. В противном случае замените `demo` на ваш tenant ID.

Чтобы показывать комментарии только на записях, где редактор установил поле в `true`, используйте вместо этого `post.fields.commentsEnabled === true`.

Скрытие виджета не удаляет комментарии записи. Когда поле возвращают обратно, существующая ветка снова отображается, так как она по-прежнему хранится под ID записи.

Чтобы разрешить чтение существующих комментариев, запретив новые, оставьте виджет и передайте компоненту `readonly={true}` вместо его скрытия. См. [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly).