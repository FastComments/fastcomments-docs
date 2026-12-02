Булово поље на типу садржаја омогућава уредницима да искључе коментаре за појединачне уносе. Фронтенд чита поље и приказује виџет само када су коментари омогућени.

#### Додавање поља у Content-Type Builder-у

Content-Type Builder је доступан само када Strapi ради у развојном режиму.

1. Отворите Content-Type Builder и изаберите тип колекције, на пример Article.
2. Кликните на Add another field и изаберите Boolean.
3. Унесите `commentsEnabled` као назив. У напредним подешавањима, поставите подразумевану вредност на `true`.
4. Кликните на Finish, а затим на Save.

Content-Type Builder уписује поље у `schema.json` датотеку типа садржаја, на пример `src/api/article/content-types/article/schema.json`. Атрибут се може додати и директно у ту датотеку:

[inline-code-attrs-start title = 'Атрибут у schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Провера поља у фронтенду

REST API враћа поље заједно са осталим пољима уноса. На Next.js страници из Корака 2, приказујте `FastComments` компоненту само када поље није `false`:

[inline-code-attrs-start title = 'Условни приказ'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

Ако сте пријављени на FastComments, горњи исечак садржи ваш ID станара (tenant ID). У супротном, замените `demo` вашим ID-ом станара.

Провера користи `!== false` како би уноси без вредности за ово поље, као што су уноси направљени пре додавања поља, и даље приказивали коментаре.

Сакривање виџета не брише постојеће коментаре уноса. Они се поново приказују када се поље врати на `true`.