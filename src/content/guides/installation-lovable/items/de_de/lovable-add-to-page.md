Die Seite, die den Datensatz anzeigt, sollte die Komponente importieren und ihr die Werte des Datensatzes übergeben. In diesem Beispiel hat die Seite einen Blogbeitrag in eine Variable namens `post` geladen:

[inline-code-attrs-start title = 'Kommentare auf einer Blogbeitragsseite'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In the page's JSX, after the post content:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

Der Variablenname, die Feldnamen und der Pfad hängen von Ihrem Projekt ab. Wenn das Projekt den `@`-Import-Alias nicht definiert, verwenden Sie einen relativen Pfad zur Komponente.

#### Werte

- `urlId` identifiziert den Kommentar-Thread. Verwenden Sie einen Wert, der sich nicht ändert, z. B. die Datenbank-ID des Datensatzes. Wenn stattdessen der Slug verwendet wird, beginnt eine Änderung des Slugs einen neuen Thread. Siehe [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` wird in Benachrichtigungs-E-Mails und Moderationslinks verwendet. Verwenden Sie die Adresse der veröffentlichten App, damit Links in E-Mails nicht auf die Lovable-Vorschau verweisen.
- `pageTitle` wird mit dem Thread gespeichert und in Moderationstools verwendet.

Verwenden Sie auf einer Seite, die keinen Datensatz anzeigt, einen festen Wert für `urlId`, z. B. `urlId="about"`. Jede Seite, die einen eigenen Thread haben soll, benötigt einen anderen Wert.

Wenn ein Besucher von einem Beitrag zu einem anderen wechselt, ohne dass die Seite vollständig neu geladen wird, ändert sich die `urlId`-Prop und das Widget lädt den Thread des neuen Beitrags. Dies erfordert `fastcomments-react` 4.1.4 oder höher. Um eine ältere Version zu aktualisieren, bitten Sie Lovable im Projekt-Chat, `fastcomments-react` auf die neueste Version zu aktualisieren.

Die Vorschau und die veröffentlichte App verwenden dieselben `urlId`-Werte, daher erscheinen Kommentare, die in der Vorschau gepostet wurden, auch in der veröffentlichten App.