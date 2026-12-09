Komentari se moderiraju na FastComments stranici [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) umjesto na ekranu `Comments` u WordPress administraciji. Stranica FastComments dodatka u WordPress administraciji vodi na nju. Potpuni vodič je [Moderation guide](/guide-moderation.html).

#### Odabir koliko se pregledava

Broj komentara koji trebaju pregled ovisi o postavkama odobravanja na stranici [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` prikazuje komentare čim se objave, osim ako se otkriju kao spam. Ako je ova postavka isključena, svaki komentar je skriven dok ga moderator ne odobri.
- `Only Auto Approve For Approved Users` zahtijeva odobrenje samo prvog komentara komentatora. Nakon što je jedan od njihovih komentara odobren, kasniji komentari se prikazuju bez pregleda.
- `Only Auto Approve Verified Comments` zahtijeva odobrenje samo za komentare komentatora koji nisu potvrdili svoju adresu e-pošte.
- `Automatically Un-Approve Flagged Comments` skriva komentar nakon što ga označi broj čitatelja koji ste postavili, tako da čitatelji mogu ukloniti komentar prije nego što ga moderator vidi.

Ove postavke su opisane u [How Approvals Work](/guide-moderation.html#moderation-approvals) i [Flagging](/guide-moderation.html#flagging).

#### Obrađivanje reda čekanja

- Bulk akcije odobravaju, brišu, označavaju kao spam ili označavaju kao pregledano sve odabrane komentare. `Select All` može se proširiti na sve komentare koji odgovaraju trenutnom filteru, a ne samo na komentare na trenutnoj stranici. Vidite [Bulk Actions](/guide-moderation.html#bulk-actions).
- Komentator se može zabraniti s bilo kojeg njegovog komentara, po adresi e-pošte ili po IP adresi, trajno ili s shadow banom. Vidite [Banning Users](/guide-moderation.html#banning-users).
- Stranica za moderaciju ima [tipkovničke prečace](/guide-moderation.html#keyboard-shortcuts), [filtre](/guide-moderation.html#filters) i [pretragu](/guide-moderation.html#search).
- Psovke se automatski maskiraju pomoću crne liste riječi koju možete urediti. Vidite [Masking Profanity](/guide-moderation.html#profanity-mask).

Akcije moderacije odmah se primjenjuju na posjetitelje koji imaju stranicu otvorenu. Nije potrebno čišćenje Pagely predmemorije, jer komentari nisu dio predmemoriranog HTML-a.

#### Moderiranje putem e-pošte

Administratori i moderatori mogu primati sažetak e-pošte dnevno, tjedno ili mjesečno. Sažetak navodi tri najnovija komentara koja trebaju pregled. Svaki ima poveznice za odobrenje, označavanje kao spam ili otvaranje za odgovor, bez prethodne prijave. Učestalost se postavlja na stranici [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). Vidite [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Ove e-poruke šalje FastComments i ne koriste konfiguraciju e-pošte WordPress stranice.

#### Moderiranje iz objave

Moderator koji je prijavljen može djelovati na komentar iz niti komentara na samoj objavi: prikvačiti, urediti, izbrisati, izbrisati i zabraniti komentatora, odobriti ili sakriti te označiti kao spam ili ne-spam. `Close Thread` u izborniku na vrhu područja komentara zaustavlja nove komentare na toj objavi. Vidite [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

Objava s isključenom opcijom `Allow comments` u WordPress uređivaču prikazuje svoje postojeće komentare samo za čitanje.

#### Dijeljenje posla

- Moderatori se dodaju s imenom i adresom e-pošte na stranici [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). Ne trebaju WordPress račun na Pagely stranici. Vidite [Adding Moderators](/guide-moderation.html#moderators-adding).
- Kada je SSO opcija dodatka omogućena, WordPress korisnici prijavljeni su u widget komentara sa svojim WordPress računom. Dodajte svoje WordPress administratore u [Users & Administrators](https://fastcomments.com/auth/my-account/users), a svoje moderatore u Comment Moderators s istim adresama e-pošte.
- Stranica moderatora prikazuje, za svakog moderatora, broj odobrenih, pregledanih, izbrisanih, uređenih komentara i onih označenih kao spam, te broj zabranjenih korisnika. Vidite [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups) ograničavaju koje komentare moderator vidi.

#### Automatizirana i upravljana moderacija

[AI Agents](/guide-ai-agents.html) odgovaraju na događaje poput novog komentara ili praga oznake te mogu označiti spam, zabraniti korisnike i pisati odgovore. Svaki agent počinje u dry run načinu rada, u kojem bilježi akcije koje bi poduzeo bez da ih poduzme.

[Human Moderation Services](/guide-moderation.html#human-moderation-services) je moderacija vašeg reda čekanja od strane FastComments moderatora prema vašim smjernicama.