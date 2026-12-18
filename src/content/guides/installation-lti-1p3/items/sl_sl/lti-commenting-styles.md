Ko instruktor doda FastComments prek urejevalnika LMS ali izbirnika vsebine (LTI Deep Linking umestitev), FastComments vpraša, kateri slog komentiranja uporabiti. To so isti trije slogi kot v naših vtičnikih za Moodle, Open LMS, Chamilo in Open edX.

<div class="screenshot white-bg">
    <div class="title">Izbirnik sloga komentiranja</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="Izbirnik sloga komentiranja FastComments z možnostmi Comments, Collab Chat in Collab Chat + Comments" />
</div>

#### Comments

Nitna diskusija. Uporabniki objavljajo komentarje, odgovarjajo, glasujejo in uporabljajo omembe. Možnost **Comments** je privzeto izbrana in doda isti niten komentar kot prejšnje različice integracije.

Zagoni, ki ne gredo skozi izbirnik, na primer FastComments dejavnost, dodana iz Moodle izbirnika dejavnosti, vedno uporabljajo ta slog.

#### Collab Chat

Za socialno označevanje branja. Instruktor branju da naslov in prilepi njegovo besedilo. Naslovi, seznami, povezave, tabele in oblikovanje so ohranjeni, slike pa so ohranjene, kadar se naložijo prek `https`.

Študentje odprejo branje v LMS, označijo poljuben odlomek in razpravljajo o njem v klepetu, ki se odpre neposredno ob njem. Vsi v tečaju vidijo označene odlomke in se lahko pridružijo vsaki razpravi. Študentje so prijavljeni prek LTI zagona, tako kot pri komentarjih.

#### Collab Chat + Comments

Isto branje z vgrajenimi razpravami, pod njim pa nitni odsek komentarjev za razpravo o branju kot celoti.

#### Opombe o branjih

- **Vsaka umestitev ima svoje razprave.** Branje, kopirano v drug tečaj ali v tečaj naslednjega semestra, se tam začne s svežimi razpravami. Besedilo branja je deljeno.
- **Za spremembe dodajte novo branje.** Oznake so sidrane na točno določeno besedilo branja. Ko študentje začnejo razpravljati o njem, dodajte novo branje za revidirano različico.
- **Prilepljena vsebina je očiščena.** Skripti, stili, vgrajeni okvirji in vse drugo, kar ni običajno oblikovanje dokumenta, se odstrani, ko je branje shranjeno. Branja so lahko po čiščenju velika do približno 500 KB besedila.
- **Slike se nalagajo iz izvornega gostitelja.** Slika, prilepljena v branje, se naloži od tam, kjer je gostovana, brez pošiljanja naslova strani LMS, vendar ta gostitelj vidi IP naslov študenta.