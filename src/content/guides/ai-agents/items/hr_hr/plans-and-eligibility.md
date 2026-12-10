AI Agenti dostupni su na **Flex**, **Plus**, **Business** i **Pro** planovima. Mini i Creators planovi ih ne uključuju.

### Ograničenja na razini plana

Svaka razina plana postavlja:

- **Zadane dnevne i mjesečne limite proračuna.** Možete ih smanjiti za pojedini agenta; podizanje limita na razini računa zahtijeva plan s višim stropom. Pogledajte [Pregled proračuna](#budgets-overview).

Točni brojevi prikazani su na [stranici s cijenama](https://fastcomments.com/traffic-pricing) i na stranici za naplatu vašeg računa. Također su prikazani izravno na obrascu za uređivanje agenta kako ne biste morali napuštati obrazac da biste pronašli svoj limit.

FastComments Plus uključuje AI korištenje u vrijednosti od 50 USD mjesečno, a FastComments Business i FastComments Pro uključuju 200 USD mjesečno. Flex se naplaćuje po cijeni od 20 USD na milijun tokena. Agenti koriste najnoviji z.ai GLM ili DeepSeek model, ovisno o vašem izboru, po istoj cijeni.

### Naplata mora biti valjana

AI Agenti rade samo kada tenant ima **valjanu naplatu na datoteci**. Ako način plaćanja postane nevažeći, svi agenti se pauziraju, a stranica AI Agents prikazuje banner koji upućuje osobu s ulogom **Billing Admin** da ažurira naplatu. Agenti se sami nastavljaju kada se naplata obnovi - bez ponovnog pokretanja ili nadoknade okidača koji su se aktivirali tijekom prekida.

Ovo je obavezan preduvjet: potrošnja tokena naplaćuje se na vaš račun, pa platforma neće izvršiti nijedan LLM poziv bez ispravnog načina plaćanja.

### Tko može upravljati agentima

Administratorske stranice agenata zaštićene su ulogom **Customization Admin** na nadzornoj ploči. **Comment Moderator Admini** mogu pregledavati i odlučivati o odobrenjima (vidi [Tijek odobrenja](#approval-workflow)), ali ne mogu stvarati niti uređivati agente. **Billing Admini** primaju [e-poštu s upozorenjima o proračunu](#budget-alerts) bez obzira na to imaju li pristup agentima.