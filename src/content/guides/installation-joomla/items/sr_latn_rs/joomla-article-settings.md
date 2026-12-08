Plugin dodaje **FastComments** tab u editor članaka u administraciji i na front end-u.

<div class="screenshot white-bg">
    <div class="title">FastComments tab u editoru članaka</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="FastComments tab u editoru članaka" />
</div>

| Podešavanje | Opis |
|---|---|
| **Komentari** | **Use plugin settings** primenjuje pravila kategorije iz plugina. **Show** i **Hide** ih zamenjuju za ovaj članak. |
| **Thread Identifier** | Prazno polje koristi `joomla-article-<id>`. Postavite vrednost da biste koristili drugi thread. |

Prilagođeni Thread Identifier ima dve namene:

- **Zadržavanje uvezenog thread-a.** Ako su komentari uvezeni iz drugog sistema pod drugim identifikatorom, na primer starim URL-om članka, unesite taj identifikator da biste prikazali uvezene komentare na članku.
- **Deljenje thread-a između članaka.** Članci sa istim identifikatorom prikazuju iste komentare. Kada se jedan od njih obriše, page sync ostavlja deljeni thread na mestu.