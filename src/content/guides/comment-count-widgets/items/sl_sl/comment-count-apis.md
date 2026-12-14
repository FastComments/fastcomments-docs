Obstaja nekaj končnih točk za pridobivanje števcev, odvisno od tega, kaj želite, in ali jih želite pridobiti iz brskalnika, strežnika ali z uporabo
API SDK-ja.

## Javni števci komentarjev

Javne števce komentarjev lahko pridobite z uporabo zgornjih vtičnikov ali z API-ji, ki jih ti uporabljajo. Ti API-ji so od leta 2019 nespremenjeni in
se nikoli ne bodo spremenili.

[inline-code-attrs-start title = 'Končna točka za enoten števec'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

To vrne strukturo, kot je:

[inline-code-attrs-start title = 'Odziv končne točke za enoten števec'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

Lastnost `postfix` je vedno vključena.

[inline-code-attrs-start title = 'Končna točka za množični števec'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

To vrne strukturo, kot je:

[inline-code-attrs-start title = 'Odziv končne točke za množični števec'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

Objekt `counts` je napolnjen samo za strani, ki imajo števce, zato `urlId`, ki manjka v `counts`, obravnavajte kot nič komentarjev. Vsak ključ v `counts` je `urlId` točno tako, kot ste ga poslali. Preslikava `translations` je vedno prisotna, saj jo uporablja vtičnik.

Na en klic lahko zahtevate do 2.000 `urlIds`. Zahteve z večjo količino vrnejo `422` s kodo `too-many-ids`. Za pridobivanje števcev za več strani jih razdelite na več klicev.

Množična končna točka je najboljši način za prikaz števcev za seznam strani, na primer kazalo člankov ali stran kategorije. En klic pokrije celoten seznam, iz brskalnika ali z vašega strežnika. API ključ ni potreben.

### Krediti

Vsak klic javnih končnih točk za števce porabi en Small Widget Credit in nobenih API kreditov. Množični klic porabi en kredit ne glede na število vključenih `urlIds`, zato pridobivanje števcev za seznam 50 člankov v enem množičnem klicu stane 1 kredit namesto 50.

### Vedenje javnih končnih točk / predpomnjenje

Javne končne točke imajo 60-sekundni mehanizem predpomnjenja za obravnavanje nihanj v prometu. Notranje gre za predpomnilnik LRU v pomnilniku na nivoju niti na strežniku,
tako da se lahko števci rahlo spremenijo (začasno narastejo in nato spet padejo), ko ljudje puščajo veliko komentarjev.

Javne končne točke vedno vrnejo *skupno* število komentarjev, ne števila korenskih komentarjev.

### Strežniški API-ji / SDK

Način za pridobivanje komentarjev z vašega strežnika je klic [Pages API](/guide-api.html#page-structure) in pridobitev objekta strani, ki vsebuje skupno število komentarjev
in število korenskih komentarjev. Ponujamo SDK-je, ki vam omogočajo klic tega API-ja brez ročnega sestavljanja API zahteve, in zagotavljajo tipizirane povratne vrednosti.

`GET /api/v1/pages/by-url-id` vrne eno stran. `GET /api/v1/pages` vrne vse strani na vašem računu v enem odzivu, brez paginacije, zato je na spletnem mestu z
veliko stranmi namenjen občasni popolni sinhronizaciji, ne prikazovanju števcev. Za prikaz števcev za več strani hkrati uporabite zgornjo množično končno točko za števce.