Spletna mesta, ki še vedno uporabljajo Joomla 3.9 ali 3.10, uporabljajo ločen paket, FastComments for Joomla 3. Ima iste funkcije, nastavitve in identifikatorje niti kot paket za Joomla 4.4 in novejše, ter prav tako zamenja K2-jeve lastne komentarje na K2 elementih.

Potrebuje Joomla 3.9 ali 3.10 in PHP 5.6 ali novejši. K2 je neobvezen.

## Namestitev paketa za Joomla 3

1. Prenesite `pkg_fastcomments-joomla3-<version>.zip` z [najnovejše izdaje za Joomla 3](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest).
2. V Joomla skrbniškem vmesniku pojdite na `Extensions > Manage > Install` in naložite ZIP datoteko.
3. Sledite povezavi v potrditvenem sporočilu do nastavitev vtičnika **Content - FastComments**, vnesite svoj Tenant ID in shranite.

Paket namesti vtičnik **Content - FastComments**, vtičnik **K2 - FastComments** in iste štiri module. Oba vtičnika sta ob namestitvi omogočena. Nove različice se pojavijo pod `Extensions > Manage > Update`.

## K2 elementi

Z nameščenim K2 se FastComments prikaže namesto K2-jevih lastnih komentarjev na vsakem K2 elementu, števila komentarjev pa se prikažejo v K2 seznamih. Vtičnik K2 uporablja nastavitve vtičnika **Content - FastComments** in sledi K2-jevim lastnim možnostim **Comments** za vsako kategorijo in element: element z izklopljenimi komentarji ne dobi niti pripomočka niti števila. Sinhronizacija strani in e-poštni naslovi avtorjev delujejo za K2 elemente tako kot za članke.

Zavihek **K2** v **Content - FastComments** določa identifikator nite vsakega elementa. **Item ID**, privzeta vrednost, poimenuje nit po samem ID-ju K2 elementa, na primer `9263`. Vtičnika Disqus in JComments za K2 uporabljata isti identifikator. **k2-item-ID** ga namesto tega poimenuje `k2-item-9263`.

## Premikanje K2 komentarjev iz Disqus

Če so vaši K2 elementi uporabljali vtičnik Disqus, pustite **K2 Thread Identifier** na **Item ID**. Nato uvozite svoj Disqus izvoz pod [Import](https://fastcomments.com/auth/my-account/manage-data/import) v svojem FastComments računu in označite **Use Disqus Identifiers instead of page URLs**. Vsak K2 element nato prikaže svoje stare Disqus komentarje.

## Nadgradnja na Joomla 4.4 ali novejše

Paket za Joomla 3 še naprej deluje po nadgradnji jedra spletnega mesta na Joomla 4.4, Joomla pa nato ponudi paket za Joomla 4.4 in novejše pod `System > Update > Extensions`. Lahko ga tudi [prenesete](https://github.com/FastComments/fastcomments-joomla/releases/latest) in namestite čez paket za Joomla 3. Ohrani nastavitve vtičnikov, članki pa ohranijo svoje identifikatorje niti in komentarje.

<sup>Opomba!</sup> K2 deluje samo na Joomla 3, zato K2 elementi potrebujejo nov dom, na primer Joomla članke, pred nadgradnjo. Da ohranite komentarje elementa po premiku, nastavite **Thread Identifier** novega članka na stari identifikator elementa.

Izvorna koda in izdaje so na [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).