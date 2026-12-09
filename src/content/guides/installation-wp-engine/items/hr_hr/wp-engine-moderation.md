Komentari se moderiraju na FastComments stranici [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) umjesto na zaslonu `Comments` u WordPress administraciji. Stranica FastComments dodatka u WordPress administraciji vodi na nju. Potpuna referenca je [vodič za moderaciju](/guide-moderation.html).

#### Odabir koliko se pregledava

Broj komentara koji trebaju pregled ovisi o postavkama odobravanja na stranici [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` prikazuje komentare čim se objave, osim ako se otkriju kao spam. Ako je ova postavka isključena, svaki komentar je skriven dok ga moderator ne odobri.
- `Only Auto Approve For Approved Users` zahtijeva odobrenje samo prvog komentara komentatora. Nakon što je jedan od njihovih komentara odobren, njihovi kasniji komentari prikazuju se bez pregleda.
- `Only Auto Approve Verified Comments` zahtijeva odobrenje samo za komentare komentatora koji nisu potvrdili svoju adresu e-pošte.
- `Automatically Un-Approve Flagged Comments` skriva komentar nakon što ga označi broj čitatelja koji ste postavili, tako da čitatelji mogu ukloniti komentar prije nego što ga moderator vidi.

Ove postavke opisane su u [Kako funkcioniraju odobrenja](/guide-moderation.html#moderation-approvals) i [Označavanje](/guide-moderation.html#flagging).

#### Obrađivanje reda čekanja

- Masovne akcije odobravaju, brišu, označavaju kao spam ili označavaju kao pregledano sve odabrane komentare. `Select All` može se proširiti na svaki komentar koji odgovara trenutnom filteru, a ne samo na komentare na trenutnoj stranici. Vidite [Masovne akcije](/guide-moderation.html#bulk-actions).
- Komentator se može zabraniti s bilo kojeg njegovog komentara, prema adresi e-pošte ili IP adresi, trajno ili s shadow banom. Vidite [Zabrana korisnika](/guide-moderation.html#banning-users).
- Stranica za moderaciju ima [tipkovničke prečace](/guide-moderation.html#keyboard-shortcuts), [filtre](/guide-moderation.html#filters) i [pretraživanje](/guide-moderation.html#search).
- Psovke se automatski maskiraju pomoću crne liste riječi koju možete urediti. Vidite [Maskiranje psovki](/guide-moderation.html#profanity-mask).

Moderacijske akcije odmah se primjenjuju na posjetitelje koji imaju otvorenu stranicu. WP Engine predmemoriju ne treba čistiti jer komentari nisu dio predmemoriranog HTML-a.

#### Moderiranje putem e-pošte

Administratori i moderatori mogu primati sažetak e-pošte dnevno, tjedno ili mjesečno. Sažetak navodi tri najnovija komentara koja trebaju pregled. Svaki ima poveznice za odobrenje, označavanje kao spam ili otvaranje za odgovor, bez prethodne prijave. Učestalost se postavlja na stranici [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). Vidite [Moderiranje putem e-pošte](/guide-moderation.html#moderation-via-email).

Ove e-pošte šalje FastComments i ne koriste konfiguraciju e-pošte WordPress stranice.

#### Moderiranje iz objave

Moderator koji je prijavljen može djelovati na komentar iz niti komentara na samoj objavi: prikvačiti, urediti, izbrisati, izbrisati i zabraniti komentatora, odobriti ili sakriti te označiti kao spam ili ne-spam. `Close Thread` u izborniku na vrhu područja komentara zaustavlja nove komentare na toj objavi. Vidite [Moderacijske akcije iz widgeta komentara](/guide-moderation.html#comment-actions-from-comment-widget).

Objava s isključenom opcijom `Allow comments` u WordPress uređivaču prikazuje svoje postojeće komentare samo za čitanje.

#### Dijeljenje posla

- Moderatori se dodaju s imenom i adresom e-pošte na stranici [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). Ne trebaju WordPress račun na WP Engine stranici. Vidite [Dodavanje moderatora](/guide-moderation.html#moderators-adding).
- Kada je omogućena SSO opcija dodatka, WordPress korisnici prijavljeni su u widget komentara sa svojim WordPress računom. Dodajte svoje WordPress administratore u [Users & Administrators](https://fastcomments.com/auth/my-account/users), a svoje moderatore u Comment Moderators s istim adresama e-pošte.
- Stranica moderatora prikazuje, za svakog moderatora, broj odobrenih, pregledanih, izbrisanih, uređenih i označenih kao spam komentara te broj zabranjenih korisnika. Vidite [Statistika moderatora](/guide-moderation.html#moderator-stats).
- [Moderacijske grupe](/guide-moderation.html#moderation-groups) ograničavaju koje komentare moderator vidi.

#### Automatizirana i upravljana moderacija

[AI agenti](/guide-ai-agents.html) odgovaraju na događaje poput novog komentara ili praga označavanja te mogu označiti spam, zabraniti korisnike i pisati odgovore. Svaki agent počinje u dry run načinu rada, u kojem bilježi akcije koje bi poduzeo bez da ih poduzme.

[Usluge ljudske moderacije](/guide-moderation.html#human-moderation-services) su moderacija vašeg reda čekanja od strane FastComments moderatora prema vašim smjernicama.