Met een Boolean-veld op het contenttype kunnen redacteuren reacties uitschakelen voor afzonderlijke items. De frontend leest het veld en rendert de widget alleen wanneer reacties zijn ingeschakeld.

#### Voeg het veld toe in de Content-Type Builder

De Content-Type Builder is alleen beschikbaar wanneer Strapi in development-modus draait.

1. Open de Content-Type Builder en selecteer het collection type, bijvoorbeeld Article.
2. Klik op Add another field en kies Boolean.
3. Voer `commentsEnabled` in als naam. Stel in de geavanceerde instellingen de standaardwaarde in op `true`.
4. Klik op Finish en vervolgens op Save.

De Content-Type Builder schrijft het veld naar het `schema.json`-bestand van het contenttype, bijvoorbeeld `src/api/article/content-types/article/schema.json`. Het attribuut kan ook direct aan dat bestand worden toegevoegd:

[inline-code-attrs-start title = 'schema.json attribuut'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Controleer het veld in de frontend

De REST API retourneert het veld samen met de andere velden van het item. Render in de Next.js-pagina uit Stap 2 de `FastComments`-component alleen wanneer het veld niet `false` is:

[inline-code-attrs-start title = 'Conditioneel renderen'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant ID. Vervang anders `demo` door je tenant ID.

De controle gebruikt `!== false`, zodat items zonder waarde voor het veld, zoals items die zijn aangemaakt voordat het veld werd toegevoegd, nog steeds reacties tonen.

Het verbergen van de widget verwijdert de bestaande reacties van het item niet. Ze worden weer getoond wanneer het veld weer op `true` wordt gezet.