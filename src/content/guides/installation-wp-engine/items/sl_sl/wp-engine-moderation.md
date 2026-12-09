Komentarji se moderirajo na strani FastComments [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) namesto na zaslonu `Comments` v skrbniškem vmesniku WordPress. Stran vtičnika FastComments v skrbniškem vmesniku WordPress se povezuje nanjo. Popolna referenca je [vodnik za moderiranje](/guide-moderation.html).

#### Izbira, koliko se pregleda

Število komentarjev, ki jih je treba pregledati, je odvisno od nastavitev odobritve na strani [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` prikaže komentarje takoj, ko so objavljeni, razen če so zaznani kot spam. Če je ta nastavitev izklopljena, je vsak komentar skrit, dokler ga moderator ne odobri.
- `Only Auto Approve For Approved Users` zahteva odobritev samo prvega komentarja komentatorja. Ko je en njihov komentar odobren, so njihovi poznejši komentarji prikazani brez pregleda.
- `Only Auto Approve Verified Comments` zahteva odobritev samo za komentarje komentatorjev, ki niso potrdili svojega e-poštnega naslova.
- `Automatically Un-Approve Flagged Comments` skrije komentar, potem ko ga je označilo toliko bralcev, kot ste nastavili, tako da bralci lahko odstranijo komentar, preden ga moderator vidi.

Te nastavitve so opisane v [Kako delujejo odobritve](/guide-moderation.html#moderation-approvals) in [Označevanje](/guide-moderation.html#flagging).

#### Obdelava čakalne vrste

- Množična dejanja odobrijo, izbrišejo, označijo kot spam ali označijo kot pregledane vse izbrane komentarje. `Select All` lahko razširite na vse komentarje, ki ustrezajo trenutnemu filtru, ne samo na komentarje na trenutni strani. Glejte [Množična dejanja](/guide-moderation.html#bulk-actions).
- Komentatorja je mogoče prepovedati s katerega koli njegovega komentarja, po e-poštnem naslovu ali po IP-naslovu, bodisi trajno bodisi s senco prepovedi (shadow ban). Glejte [Prepoved uporabnikov](/guide-moderation.html#banning-users).
- Stran za moderiranje ima [tipkovne bližnjice](/guide-moderation.html#keyboard-shortcuts), [filtre](/guide-moderation.html#filters) in [iskanje](/guide-moderation.html#search).
- Nezmerljivost se samodejno maskira s črno listo besed, ki jo lahko uredite. Glejte [Maskiranje nezmerljivosti](/guide-moderation.html#profanity-mask).

Dejanja moderiranja se takoj uporabijo za obiskovalce, ki imajo stran odprto. Predpomnilnika WP Engine ni treba počistiti, ker komentarji niso del predpomnjene HTML vsebine.

#### Moderiranje po e-pošti

Skrbniki in moderatorji lahko prejmejo povzetek po e-pošti dnevno, tedensko ali mesečno. Povzetek navaja tri najnovejše komentarje, ki jih je treba pregledati. Vsak ima povezave, s katerimi ga odobrite, označite kot spam ali odprete za odgovor, brez predhodne prijave. Pogostost se nastavi na strani [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). Glejte [Moderiranje po e-pošti](/guide-moderation.html#moderation-via-email).

Ta e-poštna sporočila pošilja FastComments in ne uporabljajo e-poštne konfiguracije spletnega mesta WordPress.

#### Moderiranje iz prispevka

Moderator, ki je prijavljen, lahko ukrepa na komentar iz niti komentarjev na samem prispevku: pripne, uredi, izbriše, izbriše in prepove komentatorja, odobri ali skrije ter označi kot spam ali ne-spam. `Close Thread` v meniju na vrhu področja komentarjev ustavi nove komentarje na tem prispevku. Glejte [Dejanja moderiranja iz pripomočka za komentarje](/guide-moderation.html#comment-actions-from-comment-widget).

Prispevek z izklopljeno možnostjo `Allow comments` v urejevalniku WordPress prikaže svoje obstoječe komentarje samo za branje.

#### Delitev dela

- Moderatorje dodate z imenom in e-poštnim naslovom na strani [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). Ne potrebujejo računa WordPress na spletnem mestu WP Engine. Glejte [Dodajanje moderatorjev](/guide-moderation.html#moderators-adding).
- Ko je omogočena možnost SSO vtičnika, so uporabniki WordPress prijavljeni v pripomoček za komentarje s svojim računom WordPress. Dodajte svoje skrbnike WordPress v [Users & Administrators](https://fastcomments.com/auth/my-account/users) in svoje moderatorje v Comment Moderators z istimi e-poštnimi naslovi.
- Stran moderatorjev prikazuje za vsakega moderatorja število odobrenih, pregledanih, izbrisanih, urejenih in označenih kot spam komentarjev ter število prepovedanih uporabnikov. Glejte [Statistika moderatorjev](/guide-moderation.html#moderator-stats).
- [Skupine za moderiranje](/guide-moderation.html#moderation-groups) omejijo, katere komentarje moderator vidi.

#### Samodejno in upravljano moderiranje

[AI agenti](/guide-ai-agents.html) se odzivajo na dogodke, kot je nov komentar ali prag označbe, in lahko označijo spam, prepovejo uporabnike in napišejo odgovore. Vsak agent se zažene v načinu suhega zagona (dry run), v katerem zabeleži dejanja, ki bi jih izvedel, brez da bi jih izvedel.

[Storitve človeškega moderiranja](/guide-moderation.html#human-moderation-services) so moderiranje vaše čakalne vrste s strani moderatorjev FastComments po vaših smernicah.