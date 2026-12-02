Кожен документ Sanity має `_id`, і цей ID не можна змінити після створення документа. Використання `_id` як ID гілки FastComments зберігає коментарі прив'язаними до документа, коли змінюються його slug, заголовок або URL.

Фронтенд зазвичай завантажує документ за його slug. Приклади в цьому посібнику використовують тип документа з назвою `post` з полем `slug`. Замініть їх на назви вашого власного типу документа та поля.

Створіть клієнт за допомогою `@sanity/client`, наприклад у `sanity/client.ts`. Замініть ID проєкту та датасет на значення вашого проєкту Sanity:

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

Отримайте документ за slug і виберіть його `_id` за допомогою GROQ:

[inline-code-attrs-start title = 'Отримання публікації за Slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Чернетки та опублікований `_id`

Sanity зберігає неопубліковану чернетку як окремий документ, чиїй ID є опублікованим ID з префіксом `drafts.`, наприклад `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. `_id` опублікованого документа не має префікса. Фронтенд має використовувати опублікований `_id`, щоб чернетка та опублікована сторінка показували одну й ту саму гілку.

- З версією API `2025-02-19` і пізнішими запити за замовчуванням використовують перспективу `published` і повертають лише опубліковані документи, тому `_id` не має префікса.
- З перспективою `drafts`, яка використовується для попередніх переглядів, `_id` є опублікованим ID, а ID чернетки знаходиться в `_originalId`.
- З перспективою `raw`, яка є стандартною для версій API до `2025-02-19`, автентифікований запит може повертати чернетки разом з опублікованими документами. Встановіть `perspective: 'published'` у `createClient` або видаліть префікс `drafts.` з `_id` перед передачею до FastComments.