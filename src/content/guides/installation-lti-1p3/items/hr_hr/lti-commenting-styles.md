Kad god nastavnik doda FastComments putem LMS uređivača ili birača sadržaja (LTI Deep Linking postavljanje), FastComments pita koji stil komentiranja koristiti. To su isti ta tri stila kao u našim Moodle, Open LMS, Chamilo i Open edX dodacima.

<div class="screenshot white-bg">
    <div class="title">Birač stila komentiranja</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="FastComments birač stila komentiranja s opcijama Comments, Collab Chat i Collab Chat + Comments" />
</div>

#### Comments

Razgovor u nizu. Korisnici objavljuju komentare, odgovaraju, glasaju i koriste spominjanja. **Comments** je odabran prema zadanim postavkama i dodaje isti niz komentara kao ranije verzije integracije.

Pokretanja koja ne prolaze kroz birač, poput FastComments aktivnosti dodane iz Moodleovog izbornika aktivnosti, uvijek koriste ovaj stil.

#### Collab Chat

Za društvenu anotaciju teksta za čitanje. Nastavnik daje naslov teksta i zalijepi njegov sadržaj. Naslovi, popisi, poveznice, tablice i oblikovanje se zadržavaju, a slike se zadržavaju kada se učitavaju putem `https`.

Studenti otvaraju tekst u LMS-u, istaknu bilo koji odlomak i raspravljaju o njemu u razgovoru koji se otvara odmah uz njega. Svi u tečaju vide istaknute odlomke i mogu se pridružiti svakoj raspravi. Studenti su prijavljeni putem LTI pokretanja, baš kao i kod komentara.

#### Collab Chat + Comments

Isti tekst s inline raspravama, plus odjeljak komentara u nizu ispod njega za raspravu o tekstu kao cjelini.

#### Napomene o tekstovima za čitanje

- **Svako postavljanje ima vlastite rasprave.** Tekst kopiran u drugi tečaj ili u tečaj sljedećeg semestra počinje s novim raspravama tamo. Tekst teksta je dijeljen.
- **Dodajte novi tekst za promjene.** Isticanja su vezana uz točan tekst. Jednom kada studenti počnu raspravljati o njemu, dodajte novi tekst za revidiranu verziju.
- **Zalijepljeni sadržaj se čisti.** Skripte, stilovi, ugrađeni okviri i sve ostalo što nije obično oblikovanje dokumenta uklanja se prilikom spremanja teksta. Tekstovi mogu imati do oko 500 KB teksta nakon čišćenja.
- **Slike se učitavaju s izvornog hosta.** Slika zalijepljena u tekst učitava se s mjesta gdje je hostirana, bez slanja adrese LMS stranice, ali taj host vidi IP adresu studenta.