У каждого документа Sanity есть `_id`, и этот ID нельзя изменить после создания документа. Использование `_id` в качестве ID треда FastComments сохраняет привязку комментариев к документу при изменении его slug, заголовка или URL.

Фронтенд обычно загружает документ по его slug. Примеры в этом руководстве используют тип документа с именем `post` и полем `slug`. Замените их на названия вашего собственного типа документа и поля.

Создайте клиент с помощью `@sanity/client`, например в `sanity/client.ts`. Замените ID проекта и dataset на значения вашего проекта Sanity:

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

Запросите документ по slug и выберите его `_id` с помощью GROQ:

[inline-code-attrs-start title = 'Получение поста по slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Черновики и опубликованный `_id`

Sanity хранит неопубликованный черновик как отдельный документ, ID которого — это ID опубликованного документа с префиксом `drafts.`, например `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. `_id` опубликованного документа не имеет префикса. Фронтенд должен использовать опубликованный `_id`, чтобы черновик и опубликованная страница показывали один и тот же тред.

- С версией API `2025-02-19` и новее запросы по умолчанию используют перспективу `published` и возвращают только опубликованные документы, поэтому `_id` не имеет префикса.
- С перспективой `drafts`, используемой для предпросмотра, `_id` — это ID опубликованного документа, а ID черновика находится в `_originalId`.
- С перспективой `raw`, которая является значением по умолчанию для версий API до `2025-02-19`, аутентифицированный запрос может вернуть черновики вместе с опубликованными документами. Установите `perspective: 'published'` в `createClient` или удалите префикс `drafts.` из `_id` перед передачей его в FastComments.