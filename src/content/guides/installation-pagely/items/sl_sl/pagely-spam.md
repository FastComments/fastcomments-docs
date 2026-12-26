Ko je nastavitev FastComments dokončana, komentarji niso več pošiljani v WordPress. Pripomoček pošlje vsak komentar iz brskalnika obiskovalca v FastComments, kjer se preveri za neželeno pošto, preden je prikazan.

#### Izvorne WordPress končne točke za komentarje

Vtičnik blokira dva izvorna načina pošiljanja komentarja v WordPress. Zahteve na `wp-comments-post.php` in ustvarjanje komentarjev prek WordPress REST API so zavrnjene z odgovorom `403`. Boti, ki objavljajo neposredno na te končne točke, ne dodajajo več vrstic v tabelo `wp_comments`.

Vtičniki za neželeno pošto, ki filtrirajo izvorno WordPress obrazec za komentarje, kot je Akismet, ne preverjajo komentarjev, objavljenih prek FastComments. Filtriranje neželene pošte namesto tega opravi FastComments.

#### Komentarji uvoženi iz WordPress

Uvoz med nastavitvijo ohrani status, ki ga je imel vsak komentar v WordPress:

- Komentarji, označeni kot neželena pošta v WordPress, so uvoženi kot neželena pošta in ostanejo skriti.
- Komentarji, ki čakajo na moderiranje, so uvoženi kot neodobreni in ostanejo skriti.
- Komentarji v smeteh niso uvoženi.

#### Zaznavanje neželene pošte

Zaznavanje neželene pošte je privzeto omogočeno in se izvede, ko je komentar objavljen. Komentar, zaznan kot neželena pošta, je skrit, dokler ga moderator ne označi kot `Not Spam`. Komentarjev skrbnikov in moderatorjev ne preverjamo.

Zaznavalec se uči iz moderiranja. Označevanje komentarja kot `Spam` ali označevanje zaznanega komentarja kot `Not Spam` ga usposablja. Nastavitev `Spam Filter` izbere, kateri zaznavalec se uporablja:

- `Naïve Bayes (Shared)`: klasifikator, usposobljen s strani vseh računov FastComments.
- `Naïve Bayes (Isolated)`: klasifikator, usposobljen samo z dejanji moderiranja v vašem računu.
- `LLM`: velik jezikovni model. Ta možnost je na voljo na paketu Flex, kjer se obračunava po porabljenih žetonih, in na paketu Unlimited, kjer je vključena.

FastComments prav tako vodi faktor zaupanja za vsakega komentatorja na spletnem mestu, na podlagi dejavnikov, kot so kako dolgo komentirajo, koliko komentarjev imajo in ali so bili njihovi komentarji pripeti. Filter neželene pošte je manj strog za komentatorje z visokim faktorjem zaupanja.

Zaznavalci in faktor zaupanja so opisani v [Zaznavanje neželene pošte](/guide-moderation.html#spam-detection).

#### Nastavitve za veliko količino neželene pošte

Naslednje nastavitve so na strani [Nastavitve moderiranja komentarjev](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Block Spam` zavrne komentar, ki izgleda kot neželena pošta, in komentatorja prosi, da ga spremeni. Komentar ni shranjen in ne vstopi v čakalno vrsto za moderiranje.
- `How to Handle Repeat Comments` omogoča ponavljajoče se komentarje, jih blokira ali označi kot neželeno pošto in jih zadrži za moderiranje.
- `Only Auto Approve Verified Comments` skrije komentarje komentatorjev, ki niso potrdili svojega e-poštnega naslova, dokler jih moderator ne odobri.
- `Automatically Remove Unverified Comments` izbriše komentarje, ki ostanejo nepotrjeni po obdobju, ki ga izberete. Nepotrjeni komentarji, ki jih je moderator odobril, so ohranjeni.
- `Automatically Send Profane Comments to Spam` skrije komentarje, ki se ujemajo s črno listo besed, in jih označi kot neželeno pošto, namesto da bi maskirala ujemajoče besede.

#### Neželena pošta in predpomnilnik strani

Komentarje nalaga pripomoček v brskalniku in niso del HTML-ja, ki ga Pagely predpomni. Komentar, označen kot neželena pošta ali odstranjen, izgine s strani brez čiščenja predpomnilnika.