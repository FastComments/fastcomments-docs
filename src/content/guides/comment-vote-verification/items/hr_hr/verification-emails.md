Kada korisnik ostavi komentar ili glas, a nije prijavljen ili mu je račun nepotvrđen, primit će e-poštu kojom se traži potvrda te radnje.

Međutim, trudimo se da ne spamamo vaše korisnike e-porukama i ne šaljemo više od jedne e-pošte za potvrdu po sesiji. Pogledajte odjeljak Sessions za više detalja.

Prema zadanim postavkama, e-pošta za potvrdu komentara izgleda ovako:

[app-screenshot-start url='/test-e2e/email/commenter-verify-post?comment=%7B"commenterName"%3A"Alexander"%2C"comment"%3A"This%20is%20my%20comment."%2C"commentHTML"%3A"This%20is%20my%20comment."%2C"date"%3A1588812198540%7D&removedInDays=3&removedInDaysCount=3&FC_DOMAIN=https%3A%2F%2Ffastcomments.com&tenant=%7B"removeUnverifiedComments"%3Atrue%7D&verifyPostUrl=http%3A%2F%2Fexample.com&locale=en_us&API_KEY=T0ph%20123!'; linkUrl=false; selector = '.content'; alt='Zadana e-pošta za potvrdu s komentarom korisnika Alexandra i gumbom za potvrdu objave'; title='E-pošta za potvrdu komentara' app-screenshot-end]

Prema zadanim postavkama, e-pošta za potvrdu glasa izgleda ovako:

[app-screenshot-start url='/test-e2e/email/commenter-verify-vote?vote=%7B"commenterName"%3A"Devon"%2C"comment"%3A"This%20is%20my%20comment.%20I%20totally%20left%20it%20intentionally.%20Yup."%2C"date"%3A1588812198540%7D&commenterName=Devon&url=some%20-%20url&removedInDays=3&FC_DOMAIN=https%3A%2F%2Ffastcomments.com&tenant=%7B"removeUnverifiedComments"%3Atrue%7D&verifyUrl=http%3A%2F%2Fexample.com&locale=en_us&API_KEY=T0ph%20123!'; linkUrl=false; selector = '.content'; alt='Zadana e-pošta koja traži od korisnika Devona potvrdu glasa, prikazuje komentirani sadržaj i gumb za potvrdu'; title='E-pošta za potvrdu glasa' app-screenshot-end]

Prema zadanim postavkama, FastComments prikazuje svoj logo i naziv u podnožju ovih e-poruka:

[app-screenshot-start url='/test-e2e/email/commenter-verify-vote?vote=%7B"commenterName"%3A"Devon"%2C"comment"%3A"This%20is%20my%20comment.%20I%20totally%20left%20it%20intentionally.%20Yup."%2C"date"%3A1588812198540%7D&commenterName=Devon&url=some%20-%20url&removedInDays=3&FC_DOMAIN=https%3A%2F%2Ffastcomments.com&tenant=%7B"removeUnverifiedComments"%3Atrue%7D&verifyUrl=http%3A%2F%2Fexample.com&locale=en_us&API_KEY=T0ph%20123!'; linkUrl=false; selector = '.footer'; width = 700; alt='Podnožje e-pošte za potvrdu s zadanim logotipom i nazivom FastComments'; title='Podnožje e-pošte' app-screenshot-end]

Ako ste na paketima Flex, Pro ili Unlimited, [Naziv pošiljatelja, e-pošta i brendiranje mogu se prilagoditi](/guide-multiple-sites.html#from-name-email-logo).