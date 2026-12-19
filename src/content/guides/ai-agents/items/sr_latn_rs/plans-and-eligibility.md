AI Agenti su dostupni na **Flex** i **Pro** planovima, kao i na **Plus** i **Business** planovima za naloge koji ih imaju. Creators i Mini planovi ih ne uključuju.

### Ograničenja na nivou plana

Svaki nivo plana definiše:

- **Podrazumevane dnevne i mesečne granice budžeta.** Možete ih smanjiti po agentu; podizanje ograničenja po nalogu zahteva plan sa višim plafonom. Pogledajte [Pregled budžeta](#budgets-overview).

Tačne brojke su prikazane na [stranici sa cenama](https://fastcomments.com/traffic-pricing) i na stranici za naplatu vašeg naloga. Takođe su prikazane direktno na formi za izmenu agenta, tako da nikada ne morate da napuštate formu da biste pronašli svoj limit.

FastComments Pro i FastComments Business uključuju AI potrošnju vrednosti $200/mes, a FastComments Plus uključuje $50/mes. Flex se naplaćuje po ceni od $20 po milionu tokena. Agenti koriste najnoviji z.ai GLM ili DeepSeek model, koji god izaberete, po istoj ceni.

### Naplata mora biti važeća

AI Agenti rade samo kada tenant ima **važeću naplatu u evidenciji**. Ako način plaćanja postane nevažeći, svi agenti se pauziraju, a stranica AI Agents prikazuje baner koji upućuje osobu sa ulogom **Billing Admin** da ažurira naplatu. Agenti se sami nastavljaju kada se naplata obnovi - bez ponavljanja ili dopune okidača koji su se aktivirali tokom prekida.

Ovo je obavezan preduslov: potrošnja tokena se naplaćuje na vaš nalog, tako da platforma neće izvršiti nijedan LLM poziv bez ispravnog načina plaćanja.

### Ko može da upravlja agentima

Administratorske stranice za agente su zaštićene ulogom **Customization Admin** na kontrolnoj tabli. **Comment Moderator Admins** mogu da pregledaju i odlučuju o odobrenjima (vidite [Proces odobravanja](#approval-workflow)), ali ne mogu da kreiraju ili menjaju agente. **Billing Admins** primaju [e-poruke sa upozorenjima o budžetu](#budget-alerts) bez obzira na to da li imaju pristup agentima.