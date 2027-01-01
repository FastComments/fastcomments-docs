Če se obiskovalci prijavijo v vašo aplikacijo Lovable, jim Secure SSO omogoča komentiranje z računom aplikacije. Element `CommentWidget` nato prejme tudi prop `sso`, ki vsebuje podpisane podatke o uporabniku. Format je opisan v [dokumentaciji Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

Podpis je HMAC-SHA256 zgoščena vrednost, ustvarjena z vašim [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret). Ustvariti ga je treba v strežniški kodi:

- Novejše aplikacije Lovable, ki uporabljajo TanStack Start, izvajajo strežniško kodo kot server functions v aplikaciji.
- Starejše aplikacije React in Vite izvajajo strežniško kodo kot edge functions.

API secret ne dajte v komponento, v nobeno drugo kodo, ki se izvaja v brskalniku, ali v sporočilo v projektnem klepetu. Dodajte ga v Lovable pod `More` → `Secrets`. Ne shranjujte ga v spremenljivko, ki se začne z `VITE_`, ker Lovable te vrednosti vključi v kodo brskalnika.

Ko dodate skrivnost z imenom `FASTCOMMENTS_API_SECRET`, opišite funkcijo v projektnem klepetu:

[inline-code-attrs-start title = 'Poziv za Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Dodajte FastComments Secure SSO komponenti Comments. Sledite https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Ustvarite SSO podatke v strežniški kodi, za uporabnika, ki je prijavljen na strežniku. API secret preberite iz projektne skrivnosti FASTCOMMENTS_API_SECRET. V brskalnik vrnite samo userDataJSONBase64, verificationHash in timestamp. Nikoli ne vrnite API secret.

Ne sprejemajte uporabniškega ID, e-pošte ali imena iz brskalnika. Preberite jih iz seje na strežniku.

Vrnjene vrednosti podajte widgetu za komentarje v prop sso. Ustvarite nove SSO podatke ob vsakem nalaganju strani in jih ne shranjujte.
[inline-code-end]

Pred objavo preglejte generirano kodo. API secret naj se bere samo v strežniški kodi, uporabnik pa naj pride iz strežniške seje. Funkcija, ki bi podpisala uporabniške podatke, poslane iz brskalnika, bi obiskovalcu omogočila komentiranje kot drug uporabnik.