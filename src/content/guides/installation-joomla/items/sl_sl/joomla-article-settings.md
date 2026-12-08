Vtičnik doda zavihek **FastComments** v urejevalnik člankov v skrbniškem vmesniku in na sprednji strani.

<div class="screenshot white-bg">
    <div class="title">Zavihek FastComments v urejevalniku člankov</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="Zavihek FastComments v urejevalniku člankov" />
</div>

| Nastavitev | Opis |
|---|---|
| **Komentarji** | **Uporabi nastavitve vtičnika** uporabi pravila kategorij vtičnika. **Prikaži** in **Skrij** ju preglasita za ta članek. |
| **Identifikator niti** | Prazna vrednost uporabi `joomla-article-<id>`. Nastavite vrednost za uporabo druge niti. |

Identifikator niti po meri ima dve uporabi:

- **Ohranjanje uvožene niti.** Če so bili komentarji uvoženi iz drugega sistema pod drugačnim identifikatorjem, na primer starim URL-jem članka, vnesite ta identifikator, da se na članku prikažejo uvoženi komentarji.
- **Deljenje niti med članki.** Članki z istim identifikatorjem prikazujejo iste komentarje. Ko je eden od njih izbrisan, sinhronizacija strani pusti deljeno nit nedotaknjeno.