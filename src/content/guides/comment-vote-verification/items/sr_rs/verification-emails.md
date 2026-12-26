Када корисник остави коментар или гласа, а није пријављен или његов налог није верификован, примиће е-пошту којом се тражи верификација те радње.

Међутим, трудимо се да не засипамо ваше кориснике е-порукама и нећемо послати више од једне верификационе е-поруке по сесији. Погледајте одељак Sessions за више детаља.

Подразумевано, е-поруке за верификацију коментара изгледају овако:

[app-screenshot-start url='/test-e2e/email/commenter-verify-post?comment=%7B"commenterName"%3A"Alexander"%2C"comment"%3A"This%20is%20my%20comment."%2C"commentHTML"%3A"This%20is%20my%20comment."%2C"date"%3A1588812198540%7D&removedInDays=3&removedInDaysCount=3&FC_DOMAIN=https%3A%2F%2Ffastcomments.com&tenant=%7B"removeUnverifiedComments"%3Atrue%7D&verifyPostUrl=http%3A%2F%2Fexample.com&locale=en_us&API_KEY=T0ph%20123!'; linkUrl=false; selector = '.content'; alt='Подразумевана верификациона е-порука са коментаром Александра и дугметом за потврду објаве'; title='Е-порука за верификацију коментара' app-screenshot-end]

Подразумевано, е-поруке за верификацију гласа изгледају овако:

[app-screenshot-start url='/test-e2e/email/commenter-verify-vote?vote=%7B"commenterName"%3A"Devon"%2C"comment"%3A"This%20is%20my%20comment.%20I%20totally%20left%20it%20intentionally.%20Yup."%2C"date"%3A1588812198540%7D&commenterName=Devon&url=some%20-%20url&removedInDays=3&FC_DOMAIN=https%3A%2F%2Ffastcomments.com&tenant=%7B"removeUnverifiedComments"%3Atrue%7D&verifyUrl=http%3A%2F%2Fexample.com&locale=en_us&API_KEY=T0ph%20123!'; linkUrl=false; selector = '.content'; alt='Подразумевана е-порука којом се Девона тражи да потврди глас, са приказом коментара на који је гласано и дугметом за потврду'; title='Е-порука за верификацију гласа' app-screenshot-end]

Подразумевано, FastComments приказује свој лого и назив у подножју ових е-порука:

[app-screenshot-start url='/test-e2e/email/commenter-verify-vote?vote=%7B"commenterName"%3A"Devon"%2C"comment"%3A"This%20is%20my%20comment.%20I%20totally%20left%20it%20intentionally.%20Yup."%2C"date"%3A1588812198540%7D&commenterName=Devon&url=some%20-%20url&removedInDays=3&FC_DOMAIN=https%3A%2F%2Ffastcomments.com&tenant=%7B"removeUnverifiedComments"%3Atrue%7D&verifyUrl=http%3A%2F%2Fexample.com&locale=en_us&API_KEY=T0ph%20123!'; linkUrl=false; selector = '.footer'; width = 700; alt='Дно верификационе е-поруке са подразумеваним логом и називом FastComments у подножју'; title='Подножје е-поруке' app-screenshot-end]

Ако сте на Flex, Pro или Unlimited плану, [Назив пошиљаоца, е-пошта и брендирање могу се прилагодити](/guide-multiple-sites.html#from-name-email-logo).