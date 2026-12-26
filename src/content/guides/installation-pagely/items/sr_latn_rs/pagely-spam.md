Kada je FastComments podešavanje završeno, komentari se više ne šalju u WordPress. Vidžet šalje svaki komentar iz pregledača posetioca u FastComments, gde se proverava na spam pre nego što se prikaže.

#### Izvorne WordPress krajnje tačke za komentare

Dodatak blokira dva izvorna načina slanja komentara u WordPress. Zahtevi na `wp-comments-post.php` i kreiranje komentara putem WordPress REST API-ja se odbijaju sa `403` odgovorom. Botovi koji objavljuju direktno na ove krajnje tačke više ne dodaju redove u tabelu `wp_comments`.

Spam dodaci koji filtriraju izvornu WordPress formu za komentare, kao što je Akismet, ne proveravaju komentare poslate kroz FastComments. Umesto toga, filtriranje spama obavlja FastComments.

#### Komentari uvezeni iz WordPressa

Uvoz tokom podešavanja zadržava status koji je svaki komentar imao u WordPressu:

- Komentari označeni kao spam u WordPressu se uvoze kao spam i ostaju skriveni.
- Komentari koji čekaju moderaciju se uvoze kao neodobreni i ostaju skriveni.
- Komentari u smeću se ne uvoze.

#### Otkrivanje spama

Otkrivanje spama je podrazumevano omogućeno i pokreće se kada se komentar objavi. Komentar otkriven kao spam ostaje skriven dok ga moderator ne označi kao `Not Spam`. Komentari administratora i moderatora se ne proveravaju.

Detektor uči iz moderacije. Označavanje komentara kao `Spam`, ili označavanje otkrivenog komentara kao `Not Spam`, ga trenira. Podešavanje `Spam Filter` bira koji se detektor koristi:

- `Naïve Bayes (Shared)`: klasifikator treniran od strane svih FastComments naloga.
- `Naïve Bayes (Isolated)`: klasifikator treniran samo moderacionim radnjama u vašem nalogu.
- `LLM`: veliki jezički model. Ova opcija je dostupna na Flex planu, gde se naplaćuje po potrošenim tokenima, i na Unlimited planu, gde je uključena.

FastComments takođe čini faktor poverenja za svakog komentatora na sajtu, na osnovu faktora kao što su koliko dugo komentarišu, koliko komentara imaju i da li su njihovi komentari bili zakačeni. Spam filter je manje strog prema komentatorima sa visokim faktorom poverenja.

Detektori i faktor poverenja su opisani u [Spam Detection](/guide-moderation.html#spam-detection).

#### Podešavanja za veliku količinu spama

Sledeća podešavanja se nalaze na stranici [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Block Spam` odbija komentar koji liči na spam i traži od komentatora da ga promeni. Komentar se ne čuva i ne ulazi u red za moderaciju.
- `How to Handle Repeat Comments` dozvoljava ponovljene komentare, blokira ih, ili ih označava kao spam i zadržava ih za moderaciju.
- `Only Auto Approve Verified Comments` skriva komentare komentatora koji nisu potvrdili svoju imejl adresu dok ih moderator ne odobri.
- `Automatically Remove Unverified Comments` briše komentare koji su i dalje nepotvrđeni nakon perioda koji izaberete. Nepotvrđeni komentari koje je moderator odobrio se zadržavaju.
- `Automatically Send Profane Comments to Spam` skriva komentare koji se poklapaju sa crnom listom reči i označava ih kao spam, umesto da maskira poklapajuće reči.

#### Spam i keš stranice

Komentare učitava vidžet u pregledaču i oni nisu deo HTML-a koji Pagely kešira. Komentar koji je označen kao spam ili uklonjen nestaje sa stranice bez čišćenja keša.