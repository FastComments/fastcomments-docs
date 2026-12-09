Komentarji se moderirajo na strani FastComments [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) namesto na zaslonu `Comments` v skrbniškem vmesniku WordPress. Stran vtičnika FastComments v skrbniškem vmesniku WordPress se povezuje nanjo. Celotna referenca je [vodnik za moderiranje](/guide-moderation.html).

#### Izbira, koliko se pregleda

Število komentarjev, ki potrebujejo pregled, je odvisno od nastavitev odobritve na strani [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` prikaže komentarje takoj, ko so objavljeni, razen če so zaznani kot spam. Če je ta nastavitev izklopljena, je vsak komentar skrit, dokler ga moderator ne odobri.
- `Only Auto Approve For Approved Users` zahteva odobritev samo prvega komentarja komentatorja. Ko je en njihov komentar odobren, so njihovi kasnejši komentarji prikazani brez pregleda.
- `Only Auto Approve Verified Comments` zahteva odobritev samo za komentarje komentatorjev, ki niso potrdili svojega e-poštnega naslova.
- `Automatically Un-Approve Flagged Comments` skrije komentar, potem ko ga je označilo toliko bralcev, kot ste nastavili, tako da bralci lahko odstranijo komentar, preden ga moderator vidi.

Te nastavitve so opisane v [How Approvals Work](/guide-moderation.html#moderation-approvals) in [Flagging](/guide-moderation.html#flagging).

#### Obdelava čakalne vrste

- Množična dejanja odobrijo, izbrišejo, označijo kot spam ali označijo kot pregledane vse izbrane komentarje. `Select All` je mogoče razširiti na vsak komentar, ki ustreza trenutnemu filtru, ne samo na komentarje na trenutni strani. Glejte [Bulk Actions](/guide-moderation.html#bulk-actions).
- Komentatorja je mogoče blokirati s katerega koli njegovega komentarja, po e-poštnem naslovu ali IP-naslovu, bodisi trajno bodisi s senčnim blokiranjem. Glejte [Banning Users](/guide-moderation.html#banning-users).
- Stran za moderiranje ima [tipkovne bližnjice](/guide-moderation.html#keyboard-shortcuts), [filtre](/guide-moderation.html#filters) in [iskanje](/guide-moderation.html#search).
- Nezmerljivost je samodejno maskirana z uporabo seznama prepovedanih besed, ki ga lahko uredite. Glejte [Masking Profanity](/guide-moderation.html#profanity-mask).

Dejanja moderiranja se takoj uporabijo za obiskovalce, ki imajo stran odprto. Čiščenje Pagely predpomnilnika ni potrebno, ker komentarji niso del predpomnjenega HTML-ja.

#### Moderiranje po e-pošti

Skrbniki in moderatorji lahko prejmejo povzetek po e-pošti dnevno, tedensko ali mesečno. Povzetek navaja tri najnovejše komentarje, ki potrebujejo pregled. Vsak ima povezave, ki ga odobrijo, označijo kot spam ali ga odprejo za odgovor, brez predhodne prijave. Pogostost se nastavi na strani [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). Glejte [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Ta e-poštna sporočila pošilja FastComments in ne uporabljajo e-poštne konfiguracije spletnega mesta WordPress.

#### Moderiranje iz objave

Moderator, ki je prijavljen, lahko ukrepa na komentar iz niti komentarjev na sami objavi: pripni, uredi, izbriši, izbriši in blokiraj komentatorja, odobri ali skrij ter označi kot spam ali ne spam. `Close Thread` v meniju na vrhu območja komentarjev ustavi nove komentarje na tej objavi. Glejte [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

Objava z izklopljeno možnostjo `Allow comments` v urejevalniku WordPress prikaže svoje obstoječe komentarje samo za branje.

#### Delitev dela

- Moderatorje se doda z imenom in e-poštnim naslovom na strani [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). Ne potrebujejo računa WordPress na spletnem mestu Pagely. Glejte [Adding Moderators](/guide-moderation.html#moderators-adding).
- Ko je omogočena možnost SSO vtičnika, so uporabniki WordPress prijavljeni v pripomoček za komentarje s svojim računom WordPress. Dodajte svoje skrbnike WordPress v [Users & Administrators](https://fastcomments.com/auth/my-account/users) in svoje moderatorje v Comment Moderators z istimi e-poštnimi naslovi.
- Stran moderatorjev prikaže za vsakega moderatorja število odobrenih, pregledanih, izbrisanih, urejenih in kot spam označenih komentarjev ter število blokiranih uporabnikov. Glejte [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups) omejujejo, katere komentarje moderator vidi.

#### Samodejno in upravljano moderiranje

[AI Agents](/guide-ai-agents.html) se odzivajo na dogodke, kot so nov komentar ali prag označbe, in lahko označijo spam, blokirajo uporabnike in napišejo odgovore. Vsak agent se zažene v načinu preizkusnega delovanja, v katerem zabeleži dejanja, ki bi jih izvedel, brez da bi jih izvedel.

[Human Moderation Services](/guide-moderation.html#human-moderation-services) je moderiranje vaše čakalne vrste s strani moderatorjev FastComments po vaših smernicah.