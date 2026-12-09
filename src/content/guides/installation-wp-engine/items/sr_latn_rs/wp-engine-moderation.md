Komentari se moderiraju na FastComments stranici [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) umesto na ekranu `Comments` u WordPress administraciji. Stranica FastComments dodatka u WordPress administraciji vodi do nje. Kompletna referenca je [Vodič za moderaciju](/guide-moderation.html).

#### Izbor količine pregleda

Broj komentara koji zahtevaju pregled zavisi od podešavanja odobravanja na stranici [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` prikazuje komentare čim se objave, osim ako su detektovani kao spam. Ako je ovo podešavanje isključeno, svaki komentar je skriven dok ga moderator ne odobri.
- `Only Auto Approve For Approved Users` zahteva odobrenje samo za prvi komentar komentatora. Nakon što je jedan od njihovih komentara odobren, njihovi kasniji komentari se prikazuju bez pregleda.
- `Only Auto Approve Verified Comments` zahteva odobrenje samo za komentare komentatora koji nisu verifikovali svoju imejl adresu.
- `Automatically Un-Approve Flagged Comments` sakriva komentar nakon što ga označi broj čitalaca koji ste zadali, tako da čitaoci mogu ukloniti komentar pre nego što ga moderator vidi.

Ova podešavanja su opisana u [Kako funkcionišu odobrenja](/guide-moderation.html#moderation-approvals) i [Označavanje](/guide-moderation.html#flagging).

#### Rad kroz red čekanja

- Masovne akcije odobravaju, brišu, označavaju kao spam ili označavaju kao pregledane sve izabrane komentare. `Select All` može biti prošireno na svaki komentar koji odgovara trenutnom filteru, a ne samo na komentare na trenutnoj stranici. Vidite [Masovne akcije](/guide-moderation.html#bulk-actions).
- Komentator može biti banovan sa bilo kog njegovog komentara, po imejl adresi ili po IP adresi, bilo trajno bilo senkom banom. Vidite [Banovanje korisnika](/guide-moderation.html#banning-users).
- Stranica za moderaciju ima [tasterske prečice](/guide-moderation.html#keyboard-shortcuts), [filtere](/guide-moderation.html#filters) i [pretragu](/guide-moderation.html#search).
- Psovke se automatski maskiraju pomoću crne liste reči koju možete menjati. Vidite [Maskiranje psovki](/guide-moderation.html#profanity-mask).

Akcije moderacije primenjuju se odmah na posetioce koji imaju otvorenu stranicu. WP Engine keš ne mora biti čišćen, jer komentari nisu deo keširanog HTML-a.

#### Moderacija imejlom

Administratori i moderatori mogu primati sažetak imejlom dnevno, nedeljno ili mesečno. Sažetak navodi tri najnovija komentara koja zahtevaju pregled. Svaki ima linkove da ga odobrite, označite kao spam ili otvorite za odgovor, bez prethodne prijave. Učestalost se podešava na stranici [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). Vidite [Moderacija imejlom](/guide-moderation.html#moderation-via-email).

Ovi imejlovi šalju se od strane FastComments i ne koriste imejl konfiguraciju WordPress sajta.

#### Moderacija sa objave

Moderator koji je prijavljen može delovati na komentar iz niti komentara na samoj objavi: kačenje, izmena, brisanje, brisanje i banovanje komentatora, odobravanje ili skrivanje, i označavanje kao spam ili ne-spam. `Close Thread` u meniju na vrhu oblasti komentara zaustavlja nove komentare na toj objavi. Vidite [Akcije moderacije iz vidžeta za komentare](/guide-moderation.html#comment-actions-from-comment-widget).

Objava sa isključenom opcijom `Allow comments` u WordPress editoru prikazuje svoje postojeće komentare samo za čitanje.

#### Deljenje posla

- Moderatori se dodaju sa imenom i imejl adresom na stranici [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). Ne treba im WordPress nalog na WP Engine sajtu. Vidite [Dodavanje moderatora](/guide-moderation.html#moderators-adding).
- Kada je SSO opcija dodatka omogućena, WordPress korisnici su prijavljeni u vidžet za komentare sa svojim WordPress nalogom. Dodajte svoje WordPress administratore u [Users & Administrators](https://fastcomments.com/auth/my-account/users) a svoje moderatore u Comment Moderators sa istim imejl adresama.
- Stranica moderatora prikazuje, za svakog moderatora, broj odobrenih, pregledanih, izbrisanih, izmenjenih komentara i onih označenih kao spam, kao i broj banovanih korisnika. Vidite [Statistike moderatora](/guide-moderation.html#moderator-stats).
- [Grupe moderacije](/guide-moderation.html#moderation-groups) ograničavaju koje komentare moderator vidi.

#### Automatizovana i upravljana moderacija

[AI Agenti](/guide-ai-agents.html) odgovaraju na događaje kao što su novi komentar ili prag označavanja i mogu označiti spam, banovati korisnike i pisati odgovore. Svaki agent počinje u režimu probnog rada, u kome beleži akcije koje bi preduzeo bez preduzimanja istih.

[Usluge ljudske moderacije](/guide-moderation.html#human-moderation-services) je moderacija vašeg reda čekanja od strane FastComments moderatora prema vašim smernicama.