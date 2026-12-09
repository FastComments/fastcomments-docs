Widget FastComments se naloži samo na domenah, navedenih na [strani za konfiguracijo domen](https://fastcomments.com/auth/my-account/configure-domains) vašega računa. Dodajte vsako domeno, na kateri se spletno mesto odpre.

#### Domene okolij

Spletno mesto WP Engine ima lahko produkcijsko, testno (staging) in razvojno okolje. Vsako okolje ima privzeto domeno v obliki `environmentname.wpenginepowered.com` ([Upravljanje spletnih mest in okolij](https://wpengine.com/support/environments/)). Na stran za konfiguracijo domen dodajte naslednje:

- Lastne domene produkcijskega okolja, kot sta `example.com` in `www.example.com`.
- Domeno `environmentname.wpenginepowered.com` vsakega testnega ali razvojnega okolja, kjer je vtičnik aktiven.
- Domeno `environmentname.wpenginepowered.com` produkcijskega okolja, če se spletno mesto odpre na tej domeni, preden je nanjo usmerjena lastna domena.

#### Kopiranje okolij

Kopija, narejena z `Push to` ali `Pull from` v uporabniškem portalu, vključuje podatkovno bazo, če izberete `Full` ali `Custom` z izbranimi tabelami podatkovne baze ([Kopiranje okolja](https://wpengine.com/support/copy-site/)). Podatkovna baza vsebuje nastavitve vtičnika FastComments in žeton, ki povezuje vtičnik z vašim računom FastComments. Testno okolje, kopirano iz produkcijskega, naloži iste niti komentarjev kot produkcijsko, ker vtičnik vsako nit identificira po ID-ju objave v WordPressu.

Od različice 3.20.0 vtičnik zazna, da spletno mesto deluje na drugem naslovu, kot na katerem je bilo povezano. V tem okolju preneha s sinhronizacijo komentarjev in uporabnikov ter v skrbniškem vmesniku WordPressa prikaže obvestilo s tremi možnostmi:

- `This is a copy`: sinhronizacija ostane izklopljena in komentarji so v tem okolju samo za branje. To uporabite za testna in razvojna okolja.
- `The site moved`: povezava se preseli na ta naslov in sinhronizacija se tu nadaljuje. Spletno mesto na starem naslovu preneha s sinhronizacijo.
- `This is a new site`: spletno mesto se odklopi od FastComments in nastavitev se začne znova. Komentarji v WordPressu ostanejo ohranjeni.

Doktor skrbnik ne izbere, lahko obiskovalci kopije še vedno objavljajo komentarje, ti komentarji pa se pojavijo na produkcijskem spletnem mestu. Izjema je okolje, kjer WordPress poroča o vrsti okolja, ki ni `production`. Tam so komentarji samo za branje, dokler ni izbire opravljena. Po prvi kopiji produkcijskega okolja v drugo okolje izberite `This is a copy`.

Sprememba naslova WordPressa produkcijskega okolja iz njegove domene `environmentname.wpenginepowered.com` na lastno domeno po povezavi vtičnika je prav tako sprememba naslova. Komentarji na produkcijskem okolju v tem času še naprej delujejo. Za nadaljevanje sinhronizacije izberite `The site moved`.

Če želite okolje ohraniti v varnem načinu ne glede na njegov naslov, dodajte `define('FASTCOMMENTS_SAFE_MODE', true);` v njegovo datoteko `wp-config.php`. Sinhronizacija ostane izklopljena in komentarji so samo za branje, dokler ta vrstica ni odstranjena.

Konfiguracije WP Engine, kot so izključitve predpomnilnika, se med okolji ne kopirajo. Preklop `Alternate cron` preverite pri vsakem okolju posebej.