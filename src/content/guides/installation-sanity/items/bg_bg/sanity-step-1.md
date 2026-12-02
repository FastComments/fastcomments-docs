Всеки Sanity документ има `_id`, и този ID не може да бъде променян след създаването на документа. Използването на `_id` като FastComments thread ID поддържа коментарите свързани с документа, когато неговият slug, заглавие или URL се променят.

Фронтендът обикновено зарежда документ по неговия slug. Примерите в това ръководство използват тип документ с име `post` с поле `slug`. Заменете ги с имената на вашия собствен тип документ и поле.

Създайте клиент с `@sanity/client`, например в `sanity/client.ts`. Заменете project ID и dataset със стойностите на вашия Sanity проект:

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

Заявете документа по slug и изберете неговия `_id` с GROQ:

[inline-code-attrs-start title = 'Извличане на публикация по Slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id е thread ID, например "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Чернови и публикуваният `_id`

Sanity съхранява непубликувана чернова като отделен документ, чийто ID е публикуваният ID с префикса `drafts.`, например `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. `_id` на публикувания документ няма префикс. Фронтендът трябва да използва публикувания `_id`, така че черновата и публикуваната страница да показват една и съща нишка.

- С API версия `2025-02-19` и по-нови, заявките използват `published` перспектива по подразбиране и връщат само публикувани документи, така че `_id` няма префикс.
- С `drafts` перспектива, използвана за прегледи, `_id` е публикуваният ID, а ID на черновата е в `_originalId`.
- С `raw` перспектива, която е по подразбиране за API версии преди `2025-02-19`, автентикирана заявка може да върне чернови документи заедно с публикуваните. Задайте `perspective: 'published'` в `createClient`, или премахнете префикса `drafts.` от `_id` преди да го подадете на FastComments.