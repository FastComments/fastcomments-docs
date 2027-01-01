Softr Classic aplikacije imaju način rada jednostranične aplikacije (SPA) pod `Settings`, `Advanced`. Po defaultu je isključen. Kada je uključen, aplikacija prelazi s jedne stranice na drugu bez ponovnog učitavanja cijele stranice.

U SPA načinu rada, kod u zaglavlju i podnožju na razini aplikacije izvršava se samo jednom, pri prvom učitavanju stranice. FastComments kod držite u Custom Code bloku svake stranice i ne premještajte ga u postavke prilagođenog koda na razini aplikacije.

FastComments skripta uklanja widget kada se njegov element ukloni sa stranice, pa isječci u ovom vodiču ne trebaju kod za čišćenje.