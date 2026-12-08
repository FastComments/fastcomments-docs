Razširitev FastComments za Joomla doda komentarje v realnem času, klepet v živo, sodelovalni klepet in slikovni klepet Joomla člankom. Deluje s Joomla 5 in Joomla 6.

Razširitev je en sam paket, ki namesti:

- **Content - FastComments**, vtičnik, ki doda pripomoček za komentarje člankom in števce komentarjev seznamom člankov
- **FastComments - Widget**, modul, ki postavi komentarje, klepet v živo, sodelovalni klepet ali slikovni klepet na katero koli stran
- module **FastComments - Recent Comments**, **Recent Discussions** in **Top Pages**
- skupno knjižnico, ki jo uporabljajo vtičnik in moduli

<div class="screenshot white-bg">
    <div class="title">Komentarji pod Joomla člankom</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Komentarji pod Joomla člankom" />
</div>

## Namestitev paketa

1. Prenesite `pkg_fastcomments-<version>.zip` z [najnovejše izdaje](https://github.com/FastComments/fastcomments-joomla/releases/latest). Uporabite ZIP paketa, ne arhivov "Source code", ki jih ni mogoče namestiti.
2. V Joomla upravitelju pojdite na `System > Install > Extensions`.
3. Na zavihku `Upload Package File` povlecite ZIP datoteko.

Namestitveni program preveri različici Joomla in PHP, namesti vse dele paketa in omogoči vtičnik. Potrditveno sporočilo vsebuje povezavo do nastavitev vtičnika.

## Posodobitve

Paket registrira strežnik posodobitev FastComments. Nove različice se pojavijo pod `System > Update > Extensions` in se namestijo kot katera koli druga Joomla posodobitev. Nastavitve se ohranijo med posodobitvami.

<sup>Opomba!</sup> Razširitev je odvisna samo od jedra Joomla. Ni drugih razširitev ali knjižnic za namestitev.