AI agenti dostupni su na **Flex** i **Pro** planovima. Creator plan ih ne uključuje.

### Ograničenja na razini plana

Svaka razina plana postavlja:

- **Zadane dnevne i mjesečne limite proračuna.** Te limite možete smanjiti po agentu; podizanje limita na razini računa zahtijeva plan s višim stropom. Pogledajte [Pregled proračuna](#budgets-overview).

Točni brojevi prikazani su na [stranici s cijenama](https://fastcomments.com/traffic-pricing) i na stranici za naplatu vašeg računa. Također su prikazani izravno na obrascu za uređivanje agenta kako ne biste morali napuštati obrazac da pronađete svoj limit.

FastComments Pro uključuje AI korištenje u vrijednosti od $200/mjesečno. Flex se naplaćuje po cijeni od $20 po milijun tokena. Agenti koriste najnoviji z.ai GLM ili DeepSeek model, ovisno o tome koji odaberete, po istoj cijeni.

### Naplata mora biti valjana

AI agenti rade samo kada tenant ima **valjanu naplatu na datoteci**. Ako način plaćanja postane nevažeći, svi agenti se pauziraju, a stranica AI agenata prikazuje banner koji upućuje osobu s ulogom **Billing Admin** da ažurira naplatu. Agenti se sami nastavljaju kada se naplata obnovi - bez ponovnog pokretanja ili naknadne obrade okidača koji su se aktivirali tijekom prekida.

Ovo je obavezan preduvjet: potrošnja tokena naplaćuje se na vaš račun, pa platforma neće izvršiti nijedan LLM poziv bez ispravnog načina plaćanja.

### Tko može upravljati agentima

Administratorske stranice agenata zaštićene su ulogom **Customization Admin** na nadzornoj ploči. **Comment Moderator Admini** mogu pregledavati i odlučivati o odobrenjima (vidi [Tijek odobrenja](#approval-workflow)), ali ne mogu stvarati niti uređivati agente. **Billing Admini** primaju [e-poštu s upozorenjima o proračunu](#budget-alerts) bez obzira na to imaju li pristup agentima.