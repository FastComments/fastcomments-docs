Uz SSO, odnosno jedinstvenu prijavu (single sign-on), korisnici koji su prijavljeni na vašu Joomla stranicu komentiraju pod svojim Joomla računom. Nema odvojenih računa koje treba stvoriti niti sinkronizacije korisnika koju treba pokrenuti. Postavke se nalaze na kartici **Single Sign-On** dodatka.

<div class="screenshot white-bg">
    <div class="title">Postavke jedinstvene prijave</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Postavke jedinstvene prijave" />
</div>

## SSO načini rada

### None (Ništa)

Zadana vrijednost. Posjetitelji komentiraju kao gosti ili s FastComments računom.

### Secure (Sigurno)

Potpisuje identitet svakog korisnika vašim API Secret-om pomoću [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), tako da FastComments može provjeriti njegovu autentičnost. Ovo je jedini način rada koji sprječava posjetitelja da objavljuje kao drugi korisnik, te je preporučeni način nakon što se postavi API Secret. Dok se ne unese API Secret, Secure radi kao None, pa widget nikada ne traži od prijavljenih korisnika da se ponovno prijave.

### Simple (Jednostavno)

Prosljeđuje ime, e-poštu i avatar korisnika FastCommentsu bez potpisa. Nije potreban API Secret.

## Ostale postavke

| Postavka | Opis |
|---|---|
| **Commenter Name** | Prikazuje Joomla **Name** (ime) ili **Username** (korisničko ime) na komentarima. |
| **Gravatar Avatars** | Koristi Gravatar svakog korisnika kao njegov avatar. Gravatar URL sadrži hash e-pošte korisnika. |

Joomla Super Users (superkorisnici) prosljeđuju se FastCommentsu kao administratori, tako da mogu moderirati iz widgeta za komentare. Linkovi za prijavu i odjavu u widgetu vode na Joomla stranicu za prijavu i zadatak za odjavu te vraćaju korisnika na članak.

<sup>(Opcionalno)</sup> Dodajte svoje administratore u [Users & Administrators](https://fastcomments.com/auth/my-account/users) i moderatore u [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) kako biste im omogućili praćenje statistika.

## Promjena korisničkih podataka

Prije nego što se korisnički podaci potpišu, dodatak pokreće događaj `onFastCommentsUserData`. Dodatak može promijeniti podatke, na primjer dodati `displayLabel` ili postaviti `isModerator` za korisničku grupu. Argumenti događaja su `subject` (Joomla korisnik), `userData` i `mode` (`secure` ili `simple`). U [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) datoteci nalazi se primjer dodatka.

Za općenito objašnjenje kako SSO funkcionira, pogledajte [SSO odjeljak](/guide-customizations-and-configuration.html#sso) dokumentacije za prilagodbe.