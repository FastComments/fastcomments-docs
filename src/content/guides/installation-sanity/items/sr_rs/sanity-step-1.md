Сваки Sanity документ има `_id`, и ID се не може мењати након што је документ креиран. Коришћење `_id` као FastComments thread ID-ја одржава коментаре везане за документ када се промене његов slug, наслов или URL.

Фронтенд обично учитава документ преко његовог slug-а. Примери у овом водичу користе тип документа назван `post` са пољем `slug`. Замените их називима свог сопственог типа документа и поља.

Креирајте клијент помоћу `@sanity/client`, на пример у `sanity/client.ts`. Замените project ID и dataset вредностима свог Sanity пројекта:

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

Упитајте документ по slug-у и изаберите његов `_id` помоћу GROQ-а:

[inline-code-attrs-start title = 'Довлачење поста по slug-у'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Нацрти и објављени `_id`

Sanity чува необјављени нацрт као засебан документ чији је ID објављени ID са префиксом `drafts.`, на пример `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. `_id` објављеног документа нема префикс. Фронтенд мора користити објављени `_id` како нацрт и објављена страница приказују исти thread.

- Са API верзијом `2025-02-19` и новијим, упити подразумевано користе `published` перспективу и враћају само објављене документе, тако да `_id` нема префикс.
- Са `drafts` перспективом, која се користи за прегледе, `_id` је објављени ID, а ID нацрта се налази у `_originalId`.
- Са `raw` перспективом, која је подразумевана за API верзије старије од `2025-02-19`, аутентификовани упит може вратити нацрте заједно са објављеним документима. Поставите `perspective: 'published'` у `createClient`, или уклоните префикс `drafts.` из `_id` пре него што га проследите FastComments-у.