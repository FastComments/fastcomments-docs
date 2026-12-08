Stranice koje još uvijek koriste Joomla 3.9 ili 3.10 koriste zasebni paket, FastComments za Joomla 3. Ima iste značajke, postavke i identifikatore niti kao paket za Joomla 4.4 i novije, te također zamjenjuje K2-ove vlastite komentare na K2 stavkama.

Zahtijeva Joomla 3.9 ili 3.10 i PHP 5.6 ili noviji. K2 je neobavezan.

## Instalacija Joomla 3 paketa

1. Preuzmite `pkg_fastcomments-joomla3-<version>.zip` s [najnovijeg Joomla 3 izdanja](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest).
2. U Joomla administraciji idite na `Extensions > Manage > Install` i učitajte ZIP.
3. Slijedite poveznicu u potvrdnoj poruci do postavki dodatka **Content - FastComments**, unesite svoj Tenant ID i spremite.

Paket instalira dodatak **Content - FastComments**, dodatak **K2 - FastComments** i iste četiri module. Oba dodatka su omogućena nakon instalacije. Nove verzije pojavljuju se pod `Extensions > Manage > Update`.

## K2 stavke

Kada je K2 instaliran, FastComments se prikazuje umjesto K2-ovih vlastitih komentara na svakoj K2 stavki, a brojevi komentara prikazuju se u K2 popisima. K2 dodatak koristi postavke dodatka **Content - FastComments** i slijedi K2-ove vlastite opcije **Comments** za svaku kategoriju i stavku: stavka s isključenim komentarima ne dobiva widget ni brojač. Sinkronizacija stranica i e-pošta autora rade za K2 stavke kao i za članke.

Kartica **K2** u dodatku **Content - FastComments** postavlja identifikator niti svake stavke. **Item ID**, zadana opcija, naziva nit prema samom ID-u K2 stavke, npr. `9263`. Disqus i JComments K2 dodaci koriste isti identifikator. **k2-item-ID** umjesto toga naziva nit `k2-item-9263`.

## Premještanje K2 komentara s Disqus-a

Ako su vaše K2 stavke koristile Disqus dodatak, ostavite **K2 Thread Identifier** na **Item ID**. Zatim uvezite svoj Disqus izvoz pod [Import](https://fastcomments.com/auth/my-account/manage-data/import) u svom FastComments računu i označite **Use Disqus Identifiers instead of page URLs**. Svaka K2 stavka tada prikazuje svoje stare Disqus komentare.

## Nadogradnja na Joomla 4.4 ili noviji

Joomla 3 paket nastavlja raditi nakon nadogradnje jezgre stranice na Joomla 4.4, a Joomla tada nudi paket za Joomla 4.4 i novije pod `System > Update > Extensions`. Možete ga i [preuzeti](https://github.com/FastComments/fastcomments-joomla/releases/latest) i instalirati preko Joomla 3 paketa. Zadržava postavke dodataka, a članci zadržavaju svoje identifikatore niti i komentare.

<sup>Napomena!</sup> K2 radi samo na Joomla 3, pa K2 stavkama treba novi dom, poput Joomla članaka, prije nadogradnje. Da biste zadržali komentare stavke nakon premještanja, postavite **Thread Identifier** novog članka na stari identifikator stavke.

Izvorni kod i izdanja dostupni su na [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).