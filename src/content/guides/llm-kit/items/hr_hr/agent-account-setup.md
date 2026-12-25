Agent za kodiranje poput Claude Code, Cursor ili MCP-baziranog asistenta može postaviti FastComments umjesto vas, bez da vi ispunjavate obrazac za prijavu. Ovo je korisno kada od agenta zatražite da "doda komentare mojoj web stranici", a još nemate račun.

### Kako funkcionira

1. Agent stvara novi račun i prima API ključ te poveznicu za preuzimanje (claim link). API ključ odmah radi, tako da agent može konfigurirati račun i instalirati widget na vašu web stranicu.
2. Agent vam daje poveznicu za preuzimanje. Otvorite je u svom pregledniku, prijavite se ili stvorite prijavu, i potvrdite preuzimanje. Račun je tada vaš: njime upravljate vi, uključujući njegovo naplatu i API ključeve, iz upravljačke ploče. Stranica navodi API ključ koji agent drži, tako da ga možete opozvati ako više ne želite da agent, ili tko god njime upravlja, ima pristup.
3. Ako nitko ne otvori poveznicu za preuzimanje u roku od 72 sata, račun i njegov ključ brišu se. Zatražite od agenta da stvori novi.

Dok se ne preuzme, račun ima ista ograničenja kao normalno besplatno probno razdoblje, osim za API kredite: dobiva 5.000 mjesečno.

### Ako već imate račun

Svaka prijava posjeduje jedan račun. Ako otvorite poveznicu za preuzimanje dok ste prijavljeni u postojeći račun, stranica vam omogućuje izbor:

- **Prikači na moj račun** čini novi račun upravljanim zakupcem (managed tenant) računa u koji ste prijavljeni. Ovo zahtijeva plaćeni plan s white labeling opcijom, a potrošnja novog zakupca naplaćuje se vašem računu.
- **Odjavi se i preuzmi s drugom prijavom** odjavljuje vas i vraća na stranicu za preuzimanje kako biste ga preuzeli s drugom prijavom.

### Za autore agenata

Upute za agenta na [fastcomments.com/agents.md](https://fastcomments.com/agents.md) opisuju poziv za stvaranje računa, polja u odgovoru i kako predati poveznicu za preuzimanje osobi za koju radite. Poziv ne zahtijeva API ključ i ograničen je po IP adresi.