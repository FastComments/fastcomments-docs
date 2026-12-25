Svaki novi račun počinje s 30-dnevnim besplatnim probnim razdobljem. Za početak nije potrebna kartica, a ništa se ne naplaćuje dok ne spremite način plaćanja.

### Ograničenja probnog razdoblja

Dok vaš račun nema valjanih podataka za naplatu, primjenjuju se ograničenja probnog razdoblja bez obzira na odabrani plan, na primjer nekoliko stotina komentara mjesečno. Izuzetak su API krediti: dobivate mjesečne API kredite odabranog plana, do 50.000. Točne brojke i koliko ste im blizu možete vidjeti na stranici [Billing Analytics](https://fastcomments.com/auth/my-account/analytics/billing). Ako dostignete ograničenje, widget prikazuje `This FastComments.com account has exceeded its limits.`

Spremanje načina plaćanja na stranici [Billing Info](https://fastcomments.com/auth/my-account/billing-info) odmah uklanja ograničenja probnog razdoblja i primjenjuje ograničenja odabranog plana. Ako trebate ukloniti ograničenja probnog razdoblja prije nego što se odlučite, [kontaktirajte podršku](https://fastcomments.com/auth/my-account/help).

### Domena se automatski dodaju

Tijekom probnog razdoblja, stranice se automatski dodaju na vaš račun prvi put kada se widget učita s nove domene, tako da ne morate ništa konfigurirati za početak. Svaki put kada se to dogodi dobivate e-mail s poveznicom za isključivanje tog ponašanja. Na Flex planu to prestaje čim se spreme podaci za naplatu, budući da se dodatne stranice naplaćuju. Pogledajte [Multiple Sites](/guide-multiple-sites.html#domain-limits).

### Podsjetnici tijekom probnog razdoblja

Otprilike na polovici probnog razdoblja, korisnici s dozvolom `Billing Admin` dobivaju podsjetnik e-poštom. Ako probno razdoblje završi bez podataka za naplatu, podsjetnici se šalju svaka tri dana do šezdeset dana. Svaki podsjetnik sadrži poveznicu za odjavu, a prestaju čim dodate podatke za naplatu ili otkažete.

### Kada probno razdoblje završi

Na kraju probnog razdoblja ništa se ne naplaćuje automatski, jer nema pohranjene kartice. Umjesto toga:

- Tijekom prvih trideset dana nakon probnog razdoblja, widget nastavlja raditi, a vaši API krediti ostaju isti. Administratori stranice u widgetu vide obavijest da su podaci za naplatu zastarjeli i da će komentari biti skriveni nakon šezdeset dana. Posjetitelji to ne vide.
- Nakon toga, komentari su skriveni, a posjetitelji vide `This FastComments account's billing information is more than sixty days out of date.` API krediti padaju na 500 mjesečno.

Dodavanje načina plaćanja na stranici [Billing Info](https://fastcomments.com/auth/my-account/billing-info) odmah rješava oba problema. Vaši podaci se čuvaju, tako da ništa ne gubite čekanjem.

Ako ste odabrali Flex, ne naplaćuje vam se kada spremite karticu. Flex fakture izdaju se posljednjeg dana svakog mjeseca, a potrošnja u kalendarskom mjesecu u kojem ste se prijavili nikada se ne naplaćuje, tako da vaša prva faktura najranije stiže na kraju mjeseca nakon prijave. Pogledajte [When You Are Charged](#when-you-are-charged).