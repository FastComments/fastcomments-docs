Sajtovi koji još koriste Joomla 3.9 ili 3.10 koriste poseban paket, FastComments za Joomla 3. Ima iste funkcije, podešavanja i identifikatore niti kao paket za Joomla 4.4 i novije, i takođe zamenjuje K2-ove sopstvene komentare na K2 stavkama.

Potreban je Joomla 3.9 ili 3.10 i PHP 5.6 ili noviji. K2 je opciono.

## Instalacija Joomla 3 paketa

1. Preuzmite `pkg_fastcomments-joomla3-<version>.zip` sa [najnovijeg Joomla 3 izdanja](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest).
2. U Joomla administraciji, idite na `Extensions > Manage > Install` i otpremite ZIP.
3. Pratite link u poruci potvrde do podešavanja **Content - FastComments**, unesite svoj Tenant ID i sačuvajte.

Paket instalira **Content - FastComments** dodatak, **K2 - FastComments** dodatak i iste četiri module. Oba dodatka su omogućena pri instalaciji. Nove verzije se pojavljuju pod `Extensions > Manage > Update`.

## K2 stavke

Kada je K2 instaliran, FastComments se prikazuje umesto K2-ovih sopstvenih komentara na svakoj K2 stavci, a brojevi komentara se prikazuju u K2 listama. K2 dodatak koristi podešavanja **Content - FastComments** i prati K2-ove sopstvene **Comments** opcije za svaku kategoriju i stavku: stavka sa isključenim komentarima ne dobija vidžet ni broj. Sinhronizacija stranica i imejlovi autora rade za K2 stavke kao i za članke.

**K2** tab **Content - FastComments** podešava identifikator niti svake stavke. **Item ID**, podrazumevani, imenuje nit po samom K2 ID-u stavke, npr. `9263`. Disqus i JComments K2 dodaci koriste isti identifikator. **k2-item-ID** ga imenuje `k2-item-9263` umesto toga.

## Premestanje K2 komentara sa Disqus-a

Ako su vaše K2 stavke koristile Disqus dodatak, ostavite **K2 Thread Identifier** na **Item ID**. Zatim uvezite svoj Disqus eksport pod [Import](https://fastcomments.com/auth/my-account/manage-data/import) u svom FastComments nalogu i čekirajte **Use Disqus Identifiers instead of page URLs**. Svaka K2 stavka tada prikazuje svoje stare Disqus komentare.

## Nadogradnja na Joomla 4.4 ili noviji

Joomla 3 paket nastavlja da radi nakon što se jezgro sajta nadogradi na Joomla 4.4, i Joomla tada nudi paket za Joomla 4.4 i novije pod `System > Update > Extensions`. Takođe ga možete [preuzeti](https://github.com/FastComments/fastcomments-joomla/releases/latest) i instalirati preko Joomla 3 paketa. On zadržava podešavanja dodatka, a članci zadržavaju svoje identifikatore niti i komentare.

<sup>Napomena!</sup> K2 radi samo na Joomla 3, pa K2 stavkama treba novi dom, kao što su Joomla članci, pre nadogradnje. Da biste zadržali komentare stavke nakon premeštanja, postavite **Thread Identifier** novog članka na stari identifikator stavke.

Izvorni kod i izdanja su na [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).