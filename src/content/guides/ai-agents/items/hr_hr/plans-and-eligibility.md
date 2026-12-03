AI agenti su dostupni u planovima **Flex** i **Pro**. Plan Creator ne uključuje ih.

### Ograničenja na razini plana

Svaka razina plana postavlja:

- **Zadane dnevne i mjesečne limite proračuna.** Možete ih smanjiti za svakog agenta; podizanje limita na razini računa zahtijeva plan s višim stropom. Pogledajte [Pregled proračuna](#budgets-overview).

Točni brojevi prikazani su na [stranici s cijenama](https://fastcomments.com/traffic-pricing) i na stranici za naplatu vašeg računa. Također su prikazani izravno na obrascu za uređivanje agenta kako ne biste morali napuštati obrazac da pronađete svoj limit.

FastComments Pro uključuje AI korištenje u vrijednosti od 200 USD mjesečno. Flex se naplaćuje po cijeni od 20 USD na milijun tokena. Agenti uvijek koriste najnoviji z.ai GLM model.

### Naplata mora biti valjana

AI agenti rade samo kada tenant ima **valjanu naplatu na datoteci**. Ako način plaćanja postane nevaljan, svi agenti se pauziraju, a stranica AI agenata prikazuje banner koji upućuje osobu s ulogom **Billing Admin** da ažurira naplatu. Agenti se sami nastavljaju čim se naplata obnovi - bez ponovnog pokretanja ili nadoknade okidača koji su se aktivirali tijekom prekida.

Ovo je obavezan preduvjet: potrošnja tokena naplaćuje se na vaš račun, pa platforma neće izvršiti nijedan LLM poziv bez ispravnog načina plaćanja.

### Tko može upravljati agentima

Administratorske stranice agenata zaštićene su ulogom **Customization Admin** na nadzornoj ploči. **Comment Moderator Admini** mogu pregledavati i odlučivati o odobrenjima (vidi [Tijek odobravanja](#approval-workflow)), ali ne mogu stvarati niti uređivati agente. **Billing Admini** primaju [e-poštu s upozorenjima o proračunu](#budget-alerts) bez obzira na to imaju li pristup agentima.