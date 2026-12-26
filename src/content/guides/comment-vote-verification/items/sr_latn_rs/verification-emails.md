Kada korisnik ostavi komentar ili glas, a nije prijavljen, ili njegov nalog nije verifikovan, dobiće imejl sa zahtevom da potvrdi ovu radnju.

Međutim, trudimo se da ne spamujemo vaše korisnike imejlovima, i nećemo poslati više od jednog imejla za verifikaciju po sesiji. Pogledajte odeljak Sessions za više detalja.

Podrazumevano, imejlovi za verifikaciju komentara izgledaju ovako:

[app-screenshot-start url='/test-e2e/email/commenter-verify-post?comment=%7B"commenterName"%3A"Alexander"%2C"comment"%3A"This%20is%20my%20comment."%2C"commentHTML"%3A"This%20is%20my%20comment."%2C"date"%3A1588812198540%7D&removedInDays=3&removedInDaysCount=3&FC_DOMAIN=https%3A%2F%2Ffastcomments.com&tenant=%7B"removeUnverifiedComments"%3Atrue%7D&verifyPostUrl=http%3A%2F%2Fexample.com&locale=en_us&API_KEY=T0ph%20123!'; linkUrl=false; selector = '.content'; alt='Podrazumevana imejl poruka za verifikaciju koja citira Alexanderov komentar sa dugmetom za potvrdu objave'; title='Imejl za verifikaciju komentara' app-screenshot-end]

Podrazumevano, imejlovi za verifikaciju glasa izgledaju ovako:

[app-screenshot-start url='/test-e2e/email/commenter-verify-vote?vote=%7B"commenterName"%3A"Devon"%2C"comment"%3A"This%20is%20my%20comment.%20I%20totally%20left%20it%20intentionally.%20Yup."%2C"date"%3A1588812198540%7D&commenterName=Devon&url=some%20-%20url&removedInDays=3&FC_DOMAIN=https%3A%2F%2Ffastcomments.com&tenant=%7B"removeUnverifiedComments"%3Atrue%7D&verifyUrl=http%3A%2F%2Fexample.com&locale=en_us&API_KEY=T0ph%20123!'; linkUrl=false; selector = '.content'; alt='Podrazumevani imejl koji traži od Devona da potvrdi glas, prikazujući komentar na koji je glasano i dugme za potvrdu'; title='Imejl za verifikaciju glasa' app-screenshot-end]

Podrazumevano, FastComments će prikazati svoj logo i ime u podnožju ovih imejlova:

[app-screenshot-start url='/test-e2e/email/commenter-verify-vote?vote=%7B"commenterName"%3A"Devon"%2C"comment"%3A"This%20is%20my%20comment.%20I%20totally%20left%20it%20intentionally.%20Yup."%2C"date"%3A1588812198540%7D&commenterName=Devon&url=some%20-%20url&removedInDays=3&FC_DOMAIN=https%3A%2F%2Ffastcomments.com&tenant=%7B"removeUnverifiedComments"%3Atrue%7D&verifyUrl=http%3A%2F%2Fexample.com&locale=en_us&API_KEY=T0ph%20123!'; linkUrl=false; selector = '.footer'; width = 700; alt='Dno imejla za verifikaciju koji prikazuje podrazumevani FastComments logo i ime u podnožju'; title='Podnožje imejla' app-screenshot-end]

Ako ste na Flex, Pro ili Unlimited paketu, [Ime pošiljaoca, imejl i brendiranje mogu se prilagoditi](/guide-multiple-sites.html#from-name-email-logo).