Nakon što je postavljanje FastComments dovršeno, komentari se više ne šalju u WordPress. Widget šalje svaki komentar iz preglednika posjetitelja u FastComments, gdje se provjerava je li spam prije nego što se prikaže.

#### Izvorne WordPress krajnje točke za komentare

Dodatak blokira dva izvorna načina slanja komentara u WordPress. Zahtjevi na `wp-comments-post.php` i stvaranje komentara putem WordPress REST API-ja odbijaju se s odgovorom `403`. Botovi koji objavljuju izravno na te krajnje točke više ne dodaju redove u tablicu `wp_comments`.

Plugini za spam koji filtriraju izvorni WordPress obrazac za komentare, poput Akismeta, ne provjeravaju komentare objavljene putem FastComments. Filtriranje spama umjesto toga obavlja FastComments.

#### Komentari uvezeni iz WordPressa

Uvoz tijekom postavljanja zadržava status koji je svaki komentar imao u WordPressu:

- Komentari označeni kao spam u WordPressu uvoze se kao spam i ostaju skriveni.
- Komentari koji čekaju moderaciju uvoze se kao neodobreni i ostaju skriveni.
- Komentari u smeću se ne uvoze.

#### Otkrivanje spama

Otkrivanje spama omogućeno je prema zadanim postavkama i pokreće se kada se objavi komentar. Komentar otkriven kao spam ostaje skriven dok ga moderator ne označi kao `Not Spam`. Komentari administratora i moderatora se ne provjeravaju.

Detektor uči iz moderacije. Označavanje komentara kao `Spam` ili označavanje otkrivenog komentara kao `Not Spam` trenira ga. Postavka `Spam Filter` odabire koji se detektor koristi:

- `Naïve Bayes (Shared)`: klasifikator kojeg treniraju svi FastComments računi.
- `Naïve Bayes (Isolated)`: klasifikator kojeg treniraju samo akcije moderacije u vašem računu.
- `LLM`: veliki jezični model. Ova je opcija dostupna na Flex planu, gdje se naplaćuje po korištenim tokenima, i na Unlimited planu, gdje je uključena.

FastComments također vodi faktor povjerenja za svakog komentatora na stranici, na temelju čimbenika poput trajanja komentiranja, broja komentara i toga jesu li njihovi komentari bili prikvačeni. Spam filter je manje strog za komentatore s visokim faktorom povjerenja.

Detektori i faktor povjerenja opisani su u [Spam Detection](/guide-moderation.html#spam-detection).

#### Postavke za veliku količinu spama

Sljedeće postavke nalaze se na stranici [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Block Spam` odbija komentar koji izgleda kao spam i traži od komentatora da ga promijeni. Komentar se ne sprema i ne ulazi u red za moderaciju.
- `How to Handle Repeat Comments` dopušta ponovljene komentare, blokira ih ili ih označava kao spam i drži ih za moderaciju.
- `Only Auto Approve Verified Comments` skriva komentare komentatora koji nisu potvrdili svoju adresu e-pošte dok ih moderator ne odobri.
- `Automatically Remove Unverified Comments` briše komentare koji su i dalje nepotvrđeni nakon razdoblja koje odaberete. Nepotvrđeni komentari koje je moderator odobrio zadržavaju se.
- `Automatically Send Profane Comments to Spam` skriva komentare koji odgovaraju crnoj listi riječi i označava ih kao spam, umjesto da maskira pronađene riječi.

#### Spam i predmemorija stranice

Komentare učitava widget u pregledniku i nisu dio HTML-a koji Pagely predmemorira. Komentar koji je označen kao spam ili uklonjen nestaje sa stranice bez pročišćavanja predmemorije.