Sa SSO, odnosno jedinstvenim prijavljivanjem (single sign-on), korisnici koji su prijavljeni na vaš Joomla sajt komentarišu pod svojim Joomla nalogom. Nema odvojenih naloga za kreiranje niti sinhronizacije korisnika koju treba pokrenuti. Podešavanja se nalaze na **Single Sign-On** tabu dodatka.

<div class="screenshot white-bg">
    <div class="title">Podešavanja Single Sign-On</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Podešavanja Single Sign-On" />
</div>

## SSO režimi

### None (Ništa)

Podrazumevani režim. Posetioci komentarišu kao gosti ili sa FastComments nalogom.

### Secure (Siguran)

Potpisuje identitet svakog korisnika vašim API Secret pomoću [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), tako da FastComments može da ga verifikuje. Ovo je jedini režim koji sprečava posetioca da objavljuje kao drugi korisnik, i to je preporučeni režim kada je API Secret postavljen. Dok se ne unese API Secret, Secure radi kao None, tako da vidžet nikada ne traži od prijavljenih korisnika da se ponovo prijave.

### Simple (Jednostavan)

Prosleđuje ime, imejl i avatar korisnika FastComments-u bez potpisa. Nije potreban API Secret.

## Ostala podešavanja

| Podešavanje | Opis |
|---|---|
| **Commenter Name** | Prikazuje Joomla **Name** ili **Username** na komentarima. |
| **Gravatar Avatars** | Koristi Gravatar svakog korisnika kao njegov avatar. Gravatar URL sadrži heš imejl adrese korisnika. |

Joomla Super Users korisnici se prosleđuju FastComments-u kao administratori, tako da mogu da moderiraju iz vidžeta za komentare. Linkovi za prijavu i odjavu u vidžetu vode na Joomla stranicu za prijavu i odjavu i vraćaju korisnika na članak.

<sup>(Opciono)</sup> Dodajte svoje administratore u [Users & Administrators](https://fastcomments.com/auth/my-account/users) a moderatore u [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) da biste im omogućili praćenje statistika.

## Menjanje podataka korisnika

Pre nego što se podaci korisnika potpišu, dodatak pokreće `onFastCommentsUserData` događaj. Dodatak može da menja podatke, na primer da doda `displayLabel` ili postavi `isModerator` za korisničku grupu. Argumenti događaja su `subject` (Joomla korisnik), `userData` i `mode` (`secure` ili `simple`). [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) sadrži primer dodatka.

Za to kako SSO funkcioniše uopšteno, pogledajte [SSO sekciju](/guide-customizations-and-configuration.html#sso) dokumentacije za prilagođavanja.