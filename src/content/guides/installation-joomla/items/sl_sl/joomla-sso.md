Z SSO, oz. enotno prijavo (single sign-on), uporabniki, ki so prijavljeni na vašo Joomla stran, komentirajo pod svojim Joomla računom. Ni treba ustvarjati ločenih računov in ni treba poganjati sinhronizacije uporabnikov. Nastavitve so na zavihku vtičnika **Single Sign-On**.

<div class="screenshot white-bg">
    <div class="title">Nastavitve Single Sign-On</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Nastavitve Single Sign-On" />
</div>

## Načini SSO

### None

Privzeta možnost. Obiskovalci komentirajo kot gostje ali s FastComments računom.

### Secure

Podpiše identiteto vsakega uporabnika z vašim API Secret z uporabo [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), tako da jo FastComments lahko preveri. To je edini način, ki preprečuje obiskovalcu, da bi objavljal kot drug uporabnik, in je priporočeni način, ko je API Secret nastavljen. Dokler ni vnesen API Secret, deluje Secure kot None, zato vtičnik nikoli ne zahteva ponovne prijave od prijavljenih uporabnikov.

### Simple

Podaja FastComments ime, e-pošto in avatar uporabnika brez podpisa. API Secret ni potreben.

## Druge nastavitve

| Nastavitev | Opis |
|---|---|
| **Commenter Name** | Pri komentarjih prikaži Joomla **Name** ali **Username**. |
| **Gravatar Avatars** | Uporabi Gravatar vsakega uporabnika kot njegov avatar. URL Gravatarja vsebuje zgoščeno vrednost e-poštnega naslova uporabnika. |

Joomla Super Users se FastComments posredujejo kot administratorji, zato lahko moderirajo iz vtičnika za komentarje. Povezave za prijavo in odjavo v vtičniku vodijo na Joomla prijavno stran in opravilo odjave ter uporabnika vrnejo na članek.

<sup>(Neobvezno)</sup> Dodajte svoje administratorje med [Users & Administrators](https://fastcomments.com/auth/my-account/users) in moderatorje med [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators), da jim omogočite sledenje statistike.

## Sprememba podatkov uporabnika

Preden so podatki uporabnika podpisani, vtičnik sproži dogodek `onFastCommentsUserData`. Vtičnik lahko spremeni podatke, na primer da doda `displayLabel` ali nastavi `isModerator` za uporabniško skupino. Argumenti dogodka so `subject` (Joomla uporabnik), `userData` in `mode` (`secure` ali `simple`). [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) vsebuje primer vtičnika.

Za splošno delovanje SSO si oglejte [razdelek SSO](/guide-customizations-and-configuration.html#sso) v dokumentaciji za prilagoditve.