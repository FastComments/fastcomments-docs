Widget pošilja svoje zahteve na strežnike FastComments, zato aktivnost komentarjev ne prikazuje v statistiki prometa ali dnevnikih dostopa spletnega mesta WP Engine. Prijavljena je v vašem računu FastComments.

#### Merjenje aktivnosti komentarjev

[Stran Analytics](https://fastcomments.com/auth/my-account/analytics) prikazuje za račun naslednje:

- `Users Online`: število obiskovalcev, ki si trenutno ogledujejo strani z widgetom. Ta vrednost je v živo.
- `Top Pages`: strani z največ komentarji. `Sort by users online` razvrsti seznam po trenutnih obiskovalcih namesto po komentarjih.
- `Page Loads`: število odprtij strani, ki vsebujejo widget, po dnevih.
- `Comments Left`: vsi objavljeni komentarji, po dnevih, vključno z neodobrenimi komentarji in spamom.
- `Votes Left`: glasovi na komentarje, po dnevih.
- `Accounts Created`: komentatorji, ki so na spletnem mestu komentirali prvič, in novi uporabniki SSO, po dnevih.

Dnevne metrike so zamujene do ene minute. Glejte [Site Analytics](/guide-analytics.html#analytics-site).

Primerjava `Comments Left` z `Page Loads` pokaže delež ogledov objav, ki so privedli do komentarja.

Povzetek po e-pošti, poslan skrbnikom in moderatorjem, vsebuje tudi število novih komentarjev, odobrenih komentarjev, spam komentarjev in novih uporabnikov za obdobje.

#### Prikazovanje aktivnosti na spletnem mestu

Vtičnik zamenja števec komentarjev WordPress, prikazan poleg vsake objave v seznamih objav, s števcem iz FastComments. Števci se naložijo z eno zahtevo na stran po nalaganju strani, zato predpomnjena arhivska stran prikazuje trenutne števce.

Trije widgeti prikazujejo aktivnost z vsega spletnega mesta. Vsak je na voljo kot shortcode in kot widget pod `Appearance > Widgets`:

- `[fastcomments_recent_comments]` prikazuje najnovejše komentarje. Glejte [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` prikazuje objave z najnovejšo aktivnostjo komentarjev. Glejte [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` prikazuje najbolj komentirane objave. Glejte [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Ti widgeti nalagajo svojo vsebino v brskalniku, zato prikazujejo trenutne podatke na straneh, posredovanih iz predpomnilnika strani WP Engine.

#### Vračanje komentatorjev

FastComments obvešča komentatorje po e-pošti, ko nekdo odgovori na njihov komentar ali jih omeni. Komentatorji se lahko tudi naročijo na objavo in prejemajo nove komentarje takoj, v urnem povzetku ali v dnevnem povzetku. Prijavljeni komentatorji vidijo obvestila pod ikono zvončka v widgetu. Glejte [Notifications](/guide-notifications.html).

Obvestila po e-pošti pošilja FastComments in ne uporabljajo e-poštne konfiguracije spletnega mesta WordPress.

Novi komentarji, glasovi in odgovori se prikazujejo v živo obiskovalcem, ki imajo objavo odprto, brez ponovnega nalaganja strani.

#### Zmanjšanje korakov za komentiranje

Ko je omogočena možnost SSO vtičnika, lahko obiskovalci, prijavljeni v WordPress, komentirajo s svojim računom WordPress in ne ustvarijo ločenega računa. SSO se omogoči pod `SSO Settings` na strani vtičnika FastComments. Glejte [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) in opombe o prijavljenih uporabnikih v razdelku Page Cache tega vodnika.

#### Ankete

Ko je v nastavitvah prilagajanja widgeta vklopljen `Enable Polls`, se v orodno vrstico komentarjev doda gumb za anketo. Rezultati se posodabljajo v živo za vse, ki si ogledujejo objavo. Glejte [dokumentacijo anket](/guide-polls.html).