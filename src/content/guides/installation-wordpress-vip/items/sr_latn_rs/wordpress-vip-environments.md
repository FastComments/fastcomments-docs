WordPress VIP aplikacija ima jedan produkcijski environment i može imati ne-produkcijske environmente. Svaki novi environment ima convenience domain, poddomen od `go-vip.net` ili `go-vip.co`. Ne-produkcijski environment može zadržati svoj convenience domain ili koristiti custom domain. Produkcijski environment mora imati custom domain da bi bio pokrenut ([Convenience domain](https://docs.wpvip.com/domains/convenience-domains/)).

#### Data Sync

Data sync kopira kompletnu bazu podataka jednog environmenta u drugi i zamenjuje domene izvornog environmenta onima odredišnog ([Data sync between environments](https://docs.wpvip.com/databases/data-sync-between-environments/)). Baza podataka sadrži podešavanja FastComments plugin-a i token koji povezuje plugin sa vašim FastComments nalogom. Environment sinhronizovan iz produkcije učitava iste niti komentara kao produkcija, jer plugin identifikuje svaku nit po WordPress post ID-u.

Od verzije 3.20.0, plugin otkriva da sajt radi na drugoj adresi od one na koju je bio povezan. Ovo otkrivanje nije pod uticajem zamene domena. Plugin zaustavlja sinhronizaciju komentara i korisnika u tom environmentu i prikazuje obaveštenje u WordPress adminu sa tri opcije:

- `This is a copy`: sinhronizacija ostaje isključena i komentari su samo za čitanje u ovom environmentu. Koristite ovo za ne-produkcijske environmente.
- `The site moved`: veza se premešta na ovu adresu i sinhronizacija se ovde nastavlja. Sajt na staroj adresi prestaje sa sinhronizacijom.
- `This is a new site`: sajt se prekida sa FastComments i podešavanje počinje iznova. Komentari u WordPress-u se zadržavaju.

Pre nego što se izabere opcija, komentari su samo za čitanje na ne-produkcijskim environmentima. `wp_get_environment_type()` tamo vraća `development`, `staging` ili `local`, a plugin čini komentare samo za čitanje na promenjenoj adresi u bilo kom tipu environmenta osim `production`.

Izbor se čuva u bazi podataka environmenta. Sledeći data sync iz produkcije ga prepisuje, i obaveštenje se ponovo pojavljuje.

#### Zadržite Ne-Produkcijske Environmente Samo Za Čitanje

Da biste pauzirali FastComments na svim ne-produkcijskim environmentima bez izbora posle svakog data sync-a, definišite `FASTCOMMENTS_SAFE_MODE` u `/vip-config/vip-config.php`:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

Kada je ova konstanta postavljena na `true`, sinhronizacija je isključena, postojeći komentari se prikazuju samo za čitanje, i obaveštenje nije potrebno. FastComments podešavanje ne može biti završeno u environmentu gde je konstanta `true`.

#### Testiranje Objavljivanja na Ne-Produkcijskom Environmentu

Da biste testirali objavljivanje komentara, ostavite `FASTCOMMENTS_SAFE_MODE` nedefinisan u tom environmentu. Ako je njegova baza podataka kopirana iz povezanog produkcijskog environmenta, izaberite `This is a new site`. Zatim pokrenite podešavanje i povežite environment sa posebnim FastComments nalogom, tako da test komentari ne budu dodati u produkcijske niti komentara.

#### Pokretanje Sajta

Postavljanje custom domain-a kao primarnog domena u VIP Dashboard-u zamenjuje convenience domain u bazi podataka. Ako je plugin bio povezan dok je produkcijski environment koristio svoj convenience domain, ovo je promena adrese. Posetioci i dalje mogu objavljivati komentare na produkcijskom environmentu, ali sinhronizacija je pauzirana. Izaberite `The site moved` u WordPress adminu da biste je nastavili.