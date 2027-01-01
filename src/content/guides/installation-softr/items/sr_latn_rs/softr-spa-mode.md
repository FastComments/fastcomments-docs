Softr Classic aplikacije imaju single-page application (SPA) režim pod `Settings`, `Advanced`. Podrazumevano je isključen. Kada je uključen, aplikacija prelazi sa stranice na stranicu bez ponovnog učitavanja cele stranice.

U SPA režimu, kod u zaglavlju i podnožju na nivou aplikacije izvršava se samo jednom, pri prvom učitavanju stranice. Držite FastComments kod u Custom Code bloku svake stranice i ne premeštajte ga u podešavanja prilagođenog koda na nivou aplikacije.

FastComments skripta uklanja vidžet kada se njegov element ukloni sa stranice, tako da isječci u ovom vodiču ne trebaju kod za čišćenje.