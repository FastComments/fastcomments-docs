HTML widget postavljen u zaglavlje ili podnožje Duda stranice pojavljuje se na svim stranicama te stranice.

Otvorite stranicu u Duda editoru. U bočnom panelu kliknite `Add`, a zatim kliknite `Elements`. Pretražite `HTML`, a zatim povucite HTML widget u red ili stupac podnožja stranice.

Desnom tipkom miša kliknite widget i odaberite `Edit Content`. U flex načinu rada ili Editor 2.0 otvorite editor sadržaja iz plutajućeg izbornika widgeta. Zalijepite sljedeći kod u editor sadržaja:

[code-example-start config = {}; title = 'FastComments Duda kod za sve stranice'; code-example-end]

Objavite stranicu. Svaka stranica ima svoju nit komentara, jer widget identificira nit prema URL-u stranice.

Widget se također pojavljuje na stranicama na kojima komentari nisu željeni, poput kontakt stranice. Da biste prikazali komentare samo na odabranim stranicama, umjesto toga koristite metodu [određene stranice](#duda-page-step-1).