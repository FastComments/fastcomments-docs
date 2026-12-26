AI Agenti su dostupni na **Flex**, **Pro** i **Unlimited** planovima, te na **Plus** i **Business** planovima za račune koji ih imaju. Creators i Mini planovi ih ne uključuju.

### Ograničenja na razini plana

Svaka razina plana postavlja:

- **Zadane dnevne i mjesečne limite proračuna.** Možete ih smanjiti po agentu; povećanje limita računa zahtijeva plan s višim stropom. Pogledajte [Pregled proračuna](#budgets-overview).

Točni brojevi prikazani su na [stranici s cijenama](https://fastcomments.com/traffic-pricing) i na stranici za naplatu vašeg računa. Također su prikazani izravno na obrascu za uređivanje agenta kako ne biste morali napustiti obrazac da biste pronašli svoj limit.

FastComments Pro i FastComments Business uključuju AI korištenje u vrijednosti od $200/mj, a FastComments Plus uključuje $50/mj. FastComments Unlimited nema ograničenja AI korištenja ni broja agenata. Flex se naplaćuje po cijeni od $20 po milijunu tokena. Agenti koriste najnoviji z.ai GLM ili DeepSeek model, ovisno o tome koji odaberete, po istoj cijeni.

### Naplata mora biti valjana

AI Agenti rade samo kada tenant ima **valjanu naplatu na datoteci**. Ako način plaćanja postane nevažeći, svi agenti se pauziraju, a stranica AI Agenta prikazuje banner koji upućuje osobu s ulogom **Billing Admin** da ažurira naplatu. Agenti se sami nastavljaju kada se naplata obnovi - bez ponovnog pokretanja ili nadopune okidača koji su se aktivirali tijekom prekida.

Ovo je strogi preduvjet: potrošnja tokena naplaćuje se na vaš račun, pa platforma neće izvršiti nijedan LLM poziv bez ispravnog načina plaćanja.

### Tko može upravljati agentima

Administratorske stranice agenata zaštićene su ulogom **Customization Admin** na nadzornoj ploči. **Comment Moderator Admini** mogu pregledavati i odlučivati o odobrenjima (pogledajte [Tijek odobravanja](#approval-workflow)), ali ne mogu stvarati niti uređivati agente. **Billing Admini** primaju [e-poštu s upozorenjima o proračunu](#budget-alerts) bez obzira na to imaju li pristup agentima.