Predložak za pojedinačnu objavu (Single Post) stvoren u Elementorovom Theme Builderu zamjenjuje temu predloška za objave na koje se primjenjuje. Sekcija za komentare teme nije dio Elementor predloška, pa predložak treba Elementorov Post Comments widget. Theme Builder i Post Comments widget zahtijevaju Elementor Pro.

#### Dodavanje Post Comments widgeta

1. U WordPress administraciji idite na `Elementor > Theme Builder`.
2. Odaberite predložak Single Post i kliknite `Edit`. Za stvaranje novog predloška kliknite znak plus pored `Single Post`.
3. Povucite `Post Comments` widget iz panela widgeta na poziciju gdje bi se komentari trebali pojaviti, npr. ispod `Post Content` widgeta.
4. U `Content` tabu widgeta ostavite `Skin` postavljen na `Theme Comments` i `Source` postavljen na `Current Post`.
5. Kliknite `Publish`. Za novi predložak dodajte uvjet prikaza koji odabire objave na koje se primjenjuje, i kliknite `Save & Close`.

`Theme Comments` je jedina koža (skin) koju widget ima. Ona ispisuje WordPress predložak za komentare, koji FastComments plugin zamjenjuje FastComments widgetom. Kada je `Source` postavljen na `Current Post`, svaka objava prikazuje svoju vlastitu nit komentara. Kada je `Source` postavljen na `Custom`, svaka objava koja koristi predložak prikazuje nit komentara jedne objave koju odaberete.

Otvorite objavljenu objavu kako biste provjerili rezultat. Dodajte samo jedan Post Comments widget u predložak, jer plugin prikazuje jedan widget za komentare po stranici.

#### Ako se predložak ne primjenjuje

Predložak Single Post primjenjuje se samo na objave koje u postavkama stranice koriste `Default Template`. Objave postavljene na Canvas, Full Width ili drugi predložak ne koriste ga, čak i ako odgovaraju uvjetima prikaza ([Stvaranje predloška Single Post s Elementor Pro](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).