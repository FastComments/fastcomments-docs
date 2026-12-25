Svaki novi nalog počinje sa 30-dnevnim besplatnim probnim periodom. Nije potrebna kartica za početak, i ništa se ne naplaćuje dok ne sačuvate način plaćanja.

### Ograničenja probnog perioda

Dok vaš nalog nema važeće podatke za naplatu, ograničenja probnog perioda važe bez obzira na to koji ste plan izabrali, na primer nekoliko stotina komentara mesečno. API krediti su izuzetak: dobijate mesečne API kredite plana koji ste izabrali, do 50.000. Tačne brojke, i koliko ste im blizu, možete videti na stranici [Billing Analytics](https://fastcomments.com/auth/my-account/analytics/billing). Ako dostignete ograničenje, vidžet prikazuje `This FastComments.com account has exceeded its limits.`

Čuvanje načina plaćanja na stranici [Billing Info](https://fastcomments.com/auth/my-account/billing-info) odmah uklanja ograničenja probnog perioda i primenjuje ograničenja plana koji ste izabrali. Ako treba da se ograničenja probnog perioda uklone pre nego što odlučite, [kontaktirajte podršku](https://fastcomments.com/auth/my-account/help).

### Domeni se dodaju automatski

Tokom probnog perioda, sajtovi se dodaju na vaš nalog automatski prvi put kada se vidžet učita sa novog domena, tako da ne morate ništa da konfigurišete da biste počeli. Dobijate imejl svaki put kada se to desi, sa linkom za isključenje tog ponašanja. Na Flex planu ovo prestaje čim se sačuvaju podaci za naplatu, pošto se dodatni sajtovi naplaćuju. Vidite [Multiple Sites](/guide-multiple-sites.html#domain-limits).

### Podsetnici tokom probnog perioda

Otprilike na polovini probnog perioda, korisnici sa dozvolom `Billing Admin` dobijaju imejl podsetnik. Kada se probni period završi bez podataka za naplatu, imejlovi podsetnici se šalju svaka tri dana do šezdeset dana. Svaki podsetnik sadrži link za odjavu, i prestaju čim dodate podatke za naplatu ili otkažete.

### Kada se probni period završi

Ništa se ne naplaćuje automatski na kraju probnog perioda, jer nema kartice u sistemu. Umesto toga:

- Tokom prvih trideset dana nakon probnog perioda, vidžet i dalje radi i vaši API krediti ostaju isti. Administratori sajta vide obaveštenje u vidžetu da su podaci za naplatu zastareli i da će komentari biti sakriveni nakon šezdeset dana. Posetioci to ne vide.
- Nakon toga, komentari se sakrivaju i posetioci vide `This FastComments account's billing information is more than sixty days out of date.` API krediti padaju na 500 mesečno.

Dodavanje načina plaćanja na stranici [Billing Info](https://fastcomments.com/auth/my-account/billing-info) odmah rešava obe stvari. Vaši podaci se čuvaju, tako da ništa ne gubite čekanjem.

Ako ste izabrali Flex, ne naplaćuje vam se kada sačuvate karticu. Flex fakture se izdaju poslednjeg dana svakog meseca, i potrošnja u kalendarskom mesecu u kom ste se prijavili se nikada ne naplaćuje, tako da vaša prva faktura stiže najranije na kraju meseca nakon prijave. Vidite [When You Are Charged](#when-you-are-charged).