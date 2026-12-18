Kada instruktor doda FastComments kroz LMS editor ili birač sadržaja (LTI Deep Linking placement), FastComments pita koji stil komentara da koristi. To su ista tri stila kao u našim Moodle, Open LMS, Chamilo i Open edX pluginovima.

<div class="screenshot white-bg">
    <div class="title">Birač stila komentara</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="FastComments birač stila komentara sa opcijama Comments, Collab Chat i Collab Chat + Comments" />
</div>

#### Comments

Tredovana diskusija. Korisnici objavljuju komentare, odgovaraju, glasaju i koriste spominjanja. **Comments** je podrazumevano selektovan i dodaje isti niz komentara kao ranije verzije integracije.

Pokretanja koja ne prolaze kroz birač, kao što je FastComments aktivnost dodata iz Moodle birača aktivnosti, uvek koriste ovaj stil.

#### Collab Chat

Za društvenu anotaciju teksta za čitanje. Instruktor daje naslov tekstu za čitanje i nalepi njegov sadržaj. Naslovi, liste, linkovi, tabele i formatiranje se zadržavaju, a slike se zadržavaju kada se učitavaju preko `https`.

Studenti otvaraju tekst u LMS-u, označe bilo koji odlomak i diskutuju o njemu u ćaskanju koje se otvara odmah pored njega. Svi u kursu vide označene odlomke i mogu se pridružiti svakoj diskusiji. Studenti su prijavljeni kroz LTI pokretanje, kao i kod komentara.

#### Collab Chat + Comments

Isti tekst za čitanje sa inline diskusijama, plus tredovana sekcija komentara ispod njega za diskusiju o tekstu u celini.

#### Napomene o tekstovima za čitanje

- **Svaki placement ima svoje diskusije.** Tekst za čitanje kopiran u drugi kurs, ili u kurs narednog semestra, počinje sa svežim diskusijama tamo. Tekst tog čitanja je deljen.
- **Dodajte novi tekst za izmene.** Isticanja su vezana za tačan tekst čitanja. Kada studenti počnu da ga diskutuju, dodajte novo čitanje za revidiranu verziju.
- **Nalepljeni sadržaj se čisti.** Skripte, stilovi, ugrađeni okviri i sve ostalo što nije obično formatiranje dokumenta se uklanja kada se tekst sačuva. Tekstovi mogu imati do oko 500 KB teksta nakon čišćenja.
- **Slike se učitavaju sa svog originalnog hosta.** Slika nalepljena u tekst za čitanje se učitava sa mesta gde je hostovana, bez slanja adrese LMS stranice, ali taj host vidi IP adresu studenta.