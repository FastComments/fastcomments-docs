Un campo Booleano sul tipo di contenuto consente agli editor di disattivare i commenti per singole voci. Il frontend legge il campo e renderizza il widget solo quando i commenti sono abilitati.

#### Aggiungere il campo nel Content-Type Builder

Il Content-Type Builder è disponibile solo quando Strapi è in esecuzione in modalità sviluppo.

1. Apri il Content-Type Builder e seleziona il tipo di collection, ad esempio Article.
2. Fai clic su Add another field e scegli Boolean.
3. Inserisci `commentsEnabled` come nome. Nelle impostazioni avanzate, imposta il valore predefinito su `true`.
4. Fai clic su Finish, quindi su Save.

Il Content-Type Builder scrive il campo nel file `schema.json` del tipo di contenuto, ad esempio `src/api/article/content-types/article/schema.json`. L'attributo può anche essere aggiunto direttamente a quel file:

[inline-code-attrs-start title = 'Attributo in schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Verificare il campo nel frontend

L'API REST restituisce il campo insieme agli altri campi della voce. Nella pagina Next.js del Passo 2, renderizza il componente `FastComments` solo quando il campo non è `false`:

[inline-code-attrs-start title = 'Rendering condizionale'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. In caso contrario, sostituisci `demo` con il tuo tenant ID.

Il controllo utilizza `!== false` in modo che le voci senza un valore per il campo, come le voci create prima dell'aggiunta del campo, mostrino comunque i commenti.

Nascondere il widget non elimina i commenti esistenti della voce. Vengono mostrati di nuovo quando il campo viene riportato a `true`.