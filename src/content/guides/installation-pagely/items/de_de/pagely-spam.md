Sobald die FastComments-Einrichtung abgeschlossen ist, werden Kommentare nicht mehr an WordPress übermittelt. Das Widget sendet jeden Kommentar aus dem Browser des Besuchers an FastComments, wo er vor der Anzeige auf Spam geprüft wird.

#### Native WordPress-Kommentar-Endpunkte

Das Plugin blockiert die beiden nativen Wege, um einen Kommentar an WordPress zu übermitteln. Anfragen an `wp-comments-post.php` und die Erstellung von Kommentaren über die WordPress-REST-API werden mit einer `403`-Antwort abgelehnt. Bots, die direkt an diese Endpunkte posten, fügen der `wp_comments`-Tabelle keine Zeilen mehr hinzu.

Spam-Plugins, die das native WordPress-Kommentarformular filtern, wie z. B. Akismet, prüfen keine Kommentare, die über FastComments gepostet werden. Die Spam-Filterung erfolgt stattdessen durch FastComments.

#### Aus WordPress importierte Kommentare

Der Import während der Einrichtung behält den Status bei, den jeder Kommentar in WordPress hatte:

- Kommentare, die in WordPress als Spam markiert sind, werden als Spam importiert und bleiben verborgen.
- Kommentare, die auf Moderation warten, werden als nicht freigegeben importiert und bleiben verborgen.
- Kommentare im Papierkorb werden nicht importiert.

#### Spam-Erkennung

Die Spam-Erkennung ist standardmäßig aktiviert und läuft, wenn ein Kommentar gepostet wird. Ein als Spam erkannter Kommentar bleibt verborgen, bis ein Moderator ihn als `Not Spam` markiert. Kommentare von Administratoren und Moderatoren werden nicht geprüft.

Die Erkennung lernt aus der Moderation. Das Markieren eines Kommentars als `Spam` oder das Markieren eines erkannten Kommentars als `Not Spam` trainiert sie. Die Einstellung `Spam Filter` wählt aus, welcher Detektor verwendet wird:

- `Naïve Bayes (Shared)`: ein Klassifikator, der von allen FastComments-Konten trainiert wird.
- `Naïve Bayes (Isolated)`: ein Klassifikator, der nur durch die Moderationsaktionen in Ihrem Konto trainiert wird.
- `LLM`: ein großes Sprachmodell. Diese Option ist auf Flex verfügbar, wo sie nach den verwendeten Tokens abgerechnet wird, und auf Unlimited, wo sie enthalten ist.

FastComments führt außerdem einen Vertrauensfaktor für jeden Kommentator auf der Website, basierend auf Faktoren wie der Dauer seiner Kommentieraktivität, der Anzahl seiner Kommentare und ob seine Kommentare angepinnt wurden. Der Spam-Filter ist für Kommentatoren mit einem hohen Vertrauensfaktor weniger streng.

Die Detektoren und der Vertrauensfaktor sind unter [Spam Detection](/guide-moderation.html#spam-detection) beschrieben.

#### Einstellungen bei hohem Spam-Aufkommen

Die folgenden Einstellungen befinden sich auf der Seite [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Block Spam` lehnt einen Kommentar ab, der wie Spam aussieht, und fordert den Kommentator auf, ihn zu ändern. Der Kommentar wird nicht gespeichert und gelangt nicht in die Moderationswarteschlange.
- `How to Handle Repeat Comments` erlaubt wiederholte Kommentare, blockiert sie oder markiert sie als Spam und hält sie zur Moderation zurück.
- `Only Auto Approve Verified Comments` verbirgt Kommentare von Kommentatoren, die ihre E-Mail-Adresse nicht verifiziert haben, bis ein Moderator sie freigibt.
- `Automatically Remove Unverified Comments` löscht Kommentare, die nach einem von Ihnen gewählten Zeitraum noch nicht verifiziert sind. Nicht verifizierte Kommentare, die ein Moderator freigegeben hat, werden beibehalten.
- `Automatically Send Profane Comments to Spam` verbirgt Kommentare, die der Wort-Blacklist entsprechen, und markiert sie als Spam, anstatt die übereinstimmenden Wörter zu maskieren.

#### Spam und der Seiten-Cache

Kommentare werden vom Widget im Browser geladen und sind nicht Teil des HTML, das Pagely zwischenspeichert. Ein Kommentar, der als Spam markiert oder entfernt wurde, verschwindet von der Seite, ohne dass ein Cache-Purge erforderlich ist.