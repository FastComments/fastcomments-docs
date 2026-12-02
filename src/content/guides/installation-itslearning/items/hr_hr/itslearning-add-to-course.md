itslearning aplikacije proširuju izbornik **Dodaj** tečaja, a resursi stvoreni pomoću aplikacije mogu se dodati u plan.

#### Dodavanje FastComments u plan

1. Otvorite tečaj i kliknite naslov plana. Ako plan nije na početnoj stranici tečaja, pronađite ga pod karticom **Planovi**.
2. U odjeljku **Resursi i aktivnosti** kliknite **Dodaj**.
3. Kliknite **Prikaži sve** za prikaz svih dostupnih vrsta resursa.
4. Odaberite **FastComments**.
5. U postavci **Vidljivost** plana i u postavkama resursa uključite **Vidljivo studentima**.

Resursi dodani s kartice **Resursi** tečaja umjesto iz plana ne dodaju se u plan.

#### Identitet niti

Svaki FastComments resurs ima vlastitu nit komentara, ključanu na LTI ID poveznice resursa.
#### Ograničavanje javnog pristupa (preporučeno)

Prema zadanim postavkama, podaci o komentarima FastComments javno su čitljivi. Svatko tko pogodi URL niti ili API krajnju točku može vidjeti komentare, čak i izvan itslearninga. Za rasprave u tečaju ograničite pregled na korisnike koji pokreću FastComments iz itslearninga.

Otvorite svoju <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stranicu za prilagodbu widgeta</a> i stvorite pravilo s omogućenom opcijom **Require SSO To View Comments**, a zatim postavite sigurnosnu razinu na **Secure SSO** kako bi se niti mogle učitati samo putem potpisanog LTI pokretanja.

Pogledajte [Zaštita niti komentara jedinstvenom prijavom (SSO)](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za potpuni vodič, uključujući kako ograničiti pravilo na jednu domenu ili stranicu.