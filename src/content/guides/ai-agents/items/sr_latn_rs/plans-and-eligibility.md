AI agenti su dostupni na **Flex**, **Pro** i **Unlimited** planovima, kao i na **Plus** i **Business** planovima za naloge koji ih imaju. Creators i Mini planovi ih ne uključuju.

### Ograničenja na nivou plana

Svaki nivo plana definiše:

- **Podrazumevane dnevne i mesečne granice budžeta.** Možete ih smanjiti po agentu; podizanje ograničenja po nalogu zahteva plan sa višim plafonom. Pogledajte [Pregled budžeta](#budgets-overview).

Tačne brojke su prikazane na [stranici sa cenama](https://fastcomments.com/traffic-pricing) i na stranici za naplatu vašeg naloga. Prikazane su i direktno u formi za izmenu agenta, tako da nikada ne morate da napuštate formu da biste pronašli svoje ograničenje.

FastComments Pro i FastComments Business uključuju AI potrošnju vrednosti $200/mesečno, a FastComments Plus $50/mesečno. FastComments Unlimited nema ograničenje na AI potrošnju ni na broj agenata. Flex se naplaćuje po ceni od $20 po milionu tokena. Agenti koriste najnoviji z.ai GLM ili DeepSeek model, koji god izaberete, po istoj ceni.

### Naplata mora biti važeća

AI agenti rade samo kada tenant ima **važeću naplatu na datoteci**. Ako način plaćanja postane nevažeći, svi agenti se pauziraju, a stranica AI Agents prikazuje baner koji upućuje osobu sa ulogom **Billing Admin** da ažurira naplatu. Agenti se sami nastavljaju kada se naplata obnovi - bez ponavljanja ili naknadne obrade okidača koji su se aktivirali tokom prekida.

Ovo je obavezan preduslov: potrošnja tokena se naplaćuje na vaš nalog, tako da platforma neće izvršiti nijedan LLM poziv bez ispravnog načina plaćanja.

### Ko može da upravlja agentima

Administratorske stranice agenata su zaštićene ulogom **Customization Admin** na kontrolnoj tabli. **Comment Moderator Admins** mogu da pregledaju i odlučuju o odobrenjima (vidite [Proces odobravanja](#approval-workflow)), ali ne mogu da kreiraju ili menjaju agente. **Billing Admins** primaju [imejlove sa upozorenjima o budžetu](#budget-alerts) bez obzira na to da li imaju pristup agentima.