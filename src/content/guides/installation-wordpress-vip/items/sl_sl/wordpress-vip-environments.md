Aplikacija WordPress VIP ima eno produkcijsko okolje in lahko ima ne-produkcijska okolja. Vsako novo okolje ima priročno domeno, poddomeno `go-vip.net` ali `go-vip.co`. Ne-produkcijsko okolje lahko obdrži svojo priročno domeno ali uporabi domeno po meri. Produkcijsko okolje mora imeti domeno po meri, da se lahko zažene ([Convenience domain](https://docs.wpvip.com/domains/convenience-domains/)).

#### Sinhronizacija podatkov

Sinhronizacija podatkov kopira celotno bazo podatkov enega okolja v drugo in zamenja domene izvornega okolja s domenami ciljnega okolja ([Data sync between environments](https://docs.wpvip.com/databases/data-sync-between-environments/)). Baza podatkov vsebuje nastavitve vtičnika FastComments in žeton, ki povezuje vtičnik z vašim računom FastComments. Okolje, sinhronizirano iz produkcije, naloži iste niti komentarjev kot produkcija, ker vtičnik identificira vsako nit po ID-ju WordPress objave.

Od različice 3.20.0 vtičnik zazna, da spletno mesto deluje na drugem naslovu kot tistem, na katerem je bilo povezano. Ta zaznava ni prizadeta zaradi zamenjave domen. Vtičnik v tem okolju preneha sinhronizirati komentarje in uporabnike ter v WordPress administraciji prikaže obvestilo s tremi možnostmi:

- `This is a copy`: sinhronizacija ostane izklopljena in komentarji so v tem okolju samo za branje. Uporabite to za ne-produkcijska okolja.
- `The site moved`: povezava se premakne na ta naslov in sinhronizacija se tu nadaljuje. Spletno mesto na starem naslovu preneha sinhronizirati.
- `This is a new site`: spletno mesto se odklopi od FastComments in nastavitev se začne znova. Komentarji v WordPress so ohranjeni.

Preden je izbrana možnost, so komentarji na ne-produkcijskih okoljih samo za branje. `wp_get_environment_type()` tam vrne `development`, `staging` ali `local`, vtičnik pa komentarje naredi samo za branje na spremenjenem naslovu v kateri koli vrsti okolja razen `production`.

Izbira je shranjena v bazi podatkov okolja. Naslednja sinhronizacija podatkov iz produkcije jo prepiše, obvestilo pa se znova prikaže.

#### Ohranjanje ne-produkcijskih okolij samo za branje

Da ustavite FastComments na vseh ne-produkcijskih okoljih brez izbire po vsaki sinhronizaciji podatkov, definirajte `FASTCOMMENTS_SAFE_MODE` v `/vip-config/vip-config.php`:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

Ko je ta konstanta nastavljena na `true`, je sinhronizacija izklopljena, obstoječi komentarji so prikazani samo za branje, obvestilo pa ni potrebno. Nastavitve FastComments ni mogoče dokončati v okolju, kjer je konstanta `true`.

#### Testiranje objavljanja na ne-produkcijskem okolju

Za testiranje objavljanja komentarjev pustite `FASTCOMMENTS_SAFE_MODE` nedefiniran v tem okolju. Če je bila njegova baza podatkov kopirana iz povezanega produkcijskega okolja, izberite `This is a new site`. Nato zaženite nastavitev in povežite okolje z ločenim računom FastComments, da testni komentarji ne bodo dodani v produkcijske niti komentarjev.

#### Zagon spletnega mesta

Nastavitev domene po meri kot primarne domene v VIP Dashboard zamenja priročno domeno v bazi podatkov. Če je bil vtičnik povezan, ko je produkcijsko okolje uporabljalo svojo priročno domeno, gre za spremembo naslova. Obiskovalci lahko še vedno objavljajo komentarje v produkcijskem okolju, sinhronizacija pa je začasno ustavljena. Izberite `The site moved` v WordPress administraciji, da jo nadaljujete.