Dodatak dodaje **FastComments** karticu u uređivač članaka u administraciji i na front endu.

<div class="screenshot white-bg">
    <div class="title">FastComments kartica u uređivaču članaka</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="FastComments kartica u uređivaču članaka" />
</div>

| Postavka | Opis |
|---|---|
| **Komentari** | **Koristi postavke dodatka** primjenjuje pravila kategorija dodatka. **Prikaži** i **Sakrij** ih nadjačavaju za ovaj članak. |
| **Identifikator niti** | Prazno koristi `joomla-article-<id>`. Postavite vrijednost za korištenje druge niti. |

Prilagođeni identifikator niti ima dvije namjene:

- **Zadržavanje uvezene niti.** Ako su komentari uvezeni iz drugog sustava pod drugim identifikatorom, npr. starim URL-om članka, unesite taj identifikator da biste prikazali uvezene komentare na članku.
- **Dijeljenje niti između članaka.** Članci s istim identifikatorom prikazuju iste komentare. Kada se jedan od njih izbriše, sinkronizacija stranice ostavlja dijeljenu nit na mjestu.