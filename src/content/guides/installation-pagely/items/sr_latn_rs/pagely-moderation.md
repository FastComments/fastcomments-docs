Komentari se moderiraju na FastComments stranici [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) umesto na ekranu `Comments` u WordPress administraciji. FastComments stranica dodatka u WordPress administraciji vodi do nje. Kompletna referenca je [Vodič za moderaciju](/guide-moderation.html).

#### Izbor količine pregleda

Broj komentara kojima je potreban pregled zavisi od podešavanja odobravanja na stranici [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` prikazuje komentare čim budu objavljeni, osim ako se detektuju kao spam. Kada je ovo podešavanje isključeno, svaki komentar je skriven dok ga moderator ne odobri.
- `Only Auto Approve For Approved Users` zahteva odobrenje samo za prvi komentar komentatora. Nakon što je jedan od njihovih komentara odobren, njihovi kasniji komentari se prikazuju bez pregleda.
- `Only Auto Approve Verified Comments` zahteva odobrenje samo za komentare komentatora koji nisu verifikovali svoju imejl adresu.
- `Automatically Un-Approve Flagged Comments` sakriva komentar nakon što ga označi broj čitalaca koji ste zadali, tako da čitaoci mogu ukloniti komentar pre nego što ga moderator vidi.

Ova podešavanja su opisana u [Kako funkcionišu odobrenja](/guide-moderation.html#moderation-approvals) i [Označavanje](/guide-moderation.html#flagging).

#### Rad kroz red čekanja

- Masovne akcije odobravaju, brišu, označavaju kao spam ili označavaju kao pregledane sve izabrane komentare. `Select All` može biti prošireno na svaki komentar koji odgovara trenutnom filteru, a ne samo na komentare na trenutnoj stranici. Vidite [Masovne akcije](/guide-moderation.html#bulk-actions).
- Komentator može biti banovan sa bilo kog od njihovih komentara, po imejl adresi ili po IP adresi, bilo trajno ili putem shadow bana. Vidite [Bananje korisnika](/guide-moderation.html#banning-users).
- Stranica za moderaciju ima [prečice na tastaturi](/guide-moderation.html#keyboard-shortcuts), [filtere](/guide-moderation.html#filters) i [pretragu](/guide-moderation.html#search).
- Psovke se automatski maskiraju pomoću crne liste reči koju možete uređivati. Vidite [Maskiranje psovki](/guide-moderation.html#profanity-mask).

Akcije moderacije se odmah primenjuju na posetioce koji imaju otvorenu stranicu. Nije potrebno čišćenje Pagely keša, jer komentari nisu deo keširanog HTML-a.

#### Moderacija putem imejla

Administratori i moderatori mogu primati sažetak imejl svakodnevno, nedeljno ili mesečno. Sažetak navodi tri najnovija komentara kojima je potreban pregled. Svaki ima linkove kojima se odobrava, označava kao spam ili otvara za odgovor, bez prethodne prijave. Učestalost se podešava na stranici [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). Vidite [Moderacija putem imejla](/guide-moderation.html#moderation-via-email).

Ovi imejlovi se šalju od strane FastComments i ne koriste imejl konfiguraciju WordPress sajta.

#### Moderacija sa posta

Moderator koji je prijavljen može delovati na komentar iz niza komentara na samom postu: zakačiti, urediti, obrisati, obrisati i banovati komentatora, odobriti ili sakriti, i označiti kao spam ili ne spam. `Close Thread` u meniju na vrhu oblasti komentara zaustavlja nove komentare na tom postu. Vidite [Akcije moderacije iz vidžeta za komentare](/guide-moderation.html#comment-actions-from-comment-widget).

Post sa isključenom opcijom `Allow comments` u WordPress editoru prikazuje svoje postojeće komentare samo za čitanje.

#### Deljenje posla

- Moderatori se dodaju sa imenom i imejl adresom na stranici [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). Ne treba im WordPress nalog na Pagely sajtu. Vidite [Dodavanje moderatora](/guide-moderation.html#moderators-adding).
- Kada je SSO opcija dodatka omogućena, WordPress korisnici su prijavljeni na vidžet za komentare sa svojim WordPress nalogom. Dodajte svoje WordPress administratore u [Users & Administrators](https://fastcomments.com/auth/my-account/users), a svoje moderatore u Comment Moderators sa istim imejl adresama.
- Stranica moderatora prikazuje, za svakog moderatora, broj odobrenih, pregledanih, obrisanih, uređenih komentara i onih označenih kao spam, kao i broj banovanih korisnika. Vidite [Statistika moderatora](/guide-moderation.html#moderator-stats).
- [Grupe za moderaciju](/guide-moderation.html#moderation-groups) ograničavaju koje komentare moderator vidi.

#### Automatizovana i upravljana moderacija

[AI Agenti](/guide-ai-agents.html) odgovaraju na događaje kao što su novi komentar ili prag označavanja i mogu označavati spam, banovati korisnike i pisati odgovore. Svaki agent počinje u dry run režimu, u kome beleži akcije koje bi preduzeo, a da ih ne preduzima.

[Usluge ljudske moderacije](/guide-moderation.html#human-moderation-services) je moderacija vašeg reda čekanja od strane FastComments moderatora prema vašim smernicama.