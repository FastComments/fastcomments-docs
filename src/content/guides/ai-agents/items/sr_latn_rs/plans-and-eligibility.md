AI Agenti su dostupni na **Flex**, **Plus** i **Pro** planovima. Mini i Creators planovi ih ne uključuju.

### Ograničenja na nivou plana

Svaki nivo plana definiše:

- **Podrazumevane dnevne i mesečne granice budžeta.** Možete ih smanjiti za svakog agenta ponaosob; podizanje ograničenja na nivou naloga zahteva plan sa višim plafonom. Pogledajte [Pregled budžeta](#budgets-overview).

Tačne brojke su prikazane na [stranici sa cenama](https://fastcomments.com/traffic-pricing) i na stranici za naplatu vašeg naloga. Prikazane su i direktno na formi za uređivanje agenta, tako da nikada ne morate da napuštate formu da biste pronašli svoj limit.

FastComments Plus uključuje AI korišćenje vredno 50$/mesečno, a FastComments Pro 200$/mesečno. Flex se naplaćuje po ceni od 20$ na milion tokena. Agenti koriste najnoviji z.ai GLM ili DeepSeek model, koji god izaberete, po istoj ceni.

### Naplata mora biti validna

AI Agenti rade samo kada tenant ima **važeće podatke za naplatu**. Ako način plaćanja postane nevažeći, svi agenti se pauziraju, a stranica AI Agents prikazuje baner koji upućuje osobu sa **Billing Admin** ulogom da ažurira podatke za naplatu. Agenti se sami nastavljaju kada se naplata obnovi - bez ponavljanja ili dopune okidača koji su se aktivirali tokom prekida.

Ovo je obavezan preduslov: potrošnja tokena se naplaćuje na vaš nalog, tako da platforma neće izvršiti nijedan LLM poziv bez ispravnog načina plaćanja.

### Ko može da upravlja agentima

Administratorske stranice za agente su zaštićene **Customization Admin** ulogom na kontrolnoj tabli. **Comment Moderator Admins** mogu da pregledaju i odlučuju o odobrenjima (vidite [Proces odobravanja](#approval-workflow)), ali ne mogu da kreiraju ili uređuju agente. **Billing Admins** primaju [imejlove sa upozorenjima o budžetu](#budget-alerts) bez obzira na to da li imaju pristup agentima.