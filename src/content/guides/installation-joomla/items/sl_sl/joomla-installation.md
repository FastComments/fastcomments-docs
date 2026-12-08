Razširitev FastComments za Joomla doda komentarje v realnem času, live chat, collab chat in image chat Joomla člankom. Deluje s Joomla 4.4, 5 in 6. Za Joomla 3 strani, vključno s komentarji na K2 elementih, glejte [Joomla 3 in K2](#joomla-3-and-k2).

Razširitev je en sam paket, ki namesti:

- **Content - FastComments**, vtičnik, ki doda pripomoček za komentarje člankom in števce komentarjev seznamom člankov
- **FastComments - Widget**, modul, ki umesti komentarje, live chat, collab chat ali image chat na katero koli stran
- module **FastComments - Recent Comments**, **Recent Discussions** in **Top Pages**
- skupno knjižnico, ki jo uporabljajo vtičnik in moduli

<div class="screenshot white-bg">
    <div class="title">Komentarji pod Joomla člankom</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Komentarji pod Joomla člankom" />
</div>

## Namestitev paketa

1. Prenesite `pkg_fastcomments-<version>.zip` iz [najnovejše izdaje](https://github.com/FastComments/fastcomments-joomla/releases/latest). Uporabite paketni ZIP, ne arhivov "Source code", ki jih ni mogoče namestiti.
2. V Joomla skrbniškem vmesniku pojdite na `System > Install > Extensions`.
3. Na zavihku `Upload Package File` spustite datoteko ZIP.

Namestitveni program preveri različici Joomla in PHP, namesti vse dele paketa in omogoči vtičnik. Potrditveno sporočilo vsebuje povezavo do nastavitev vtičnika.

## Posodobitve

Paket registrira posodobitveni strežnik FastComments. Nove različice se pojavijo pod `System > Update > Extensions` in se namestijo kot katera koli druga Joomla posodobitev. Nastavitve se ohranijo med posodobitvami.

<sup>Opomba!</sup> Razširitev je odvisna samo od jedra Joomla. Ni drugih razširitev ali knjižnic za namestitev.