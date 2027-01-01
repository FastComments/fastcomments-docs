La pagina che mostra il record deve importare il componente e passargli i valori del record. In questo esempio, la pagina ha caricato un post del blog in una variabile denominata `post`:

[inline-code-attrs-start title = 'Commenti in una pagina di post del blog'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// Nel JSX della pagina, dopo il contenuto del post:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

Il nome della variabile, i nomi dei campi e il percorso dipendono dal tuo progetto. Se il progetto non definisce l'alias di importazione `@`, usa un percorso relativo al componente.

#### Valori

- `urlId` identifica il thread dei commenti. Usa un valore che non cambi, come l'ID del database del record. Se invece viene usato lo slug, modificare lo slug avvia un nuovo thread. Vedi [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` viene usato nelle email di notifica e nei link di moderazione. Usa l'indirizzo dell'app pubblicata, in modo che i link nelle email non puntino all'anteprima di Lovable.
- `pageTitle` viene memorizzato insieme al thread per l'uso negli strumenti di moderazione.

In una pagina che non mostra un record, usa un valore fisso per `urlId`, ad esempio `urlId="about"`. Ogni pagina che deve avere il proprio thread necessita di un valore diverso.

Quando un visitatore passa da un post a un altro senza un ricaricamento completo della pagina, la prop `urlId` cambia e il widget carica il thread del nuovo post. Questo richiede `fastcomments-react` 4.1.4 o successivo. Per aggiornare una versione precedente, chiedi a Lovable nella chat del progetto di aggiornare `fastcomments-react` all'ultima versione.

L'anteprima e l'app pubblicata usano gli stessi valori di `urlId`, quindi i commenti pubblicati nell'anteprima appaiono anche nell'app pubblicata.