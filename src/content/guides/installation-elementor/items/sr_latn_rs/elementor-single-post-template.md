Single Post šablon kreiran u Elementor-ovom Theme Builder-u zamenjuje šablon teme za objave na koje se primenjuje. Sekcija za komentare teme nije deo Elementor šablona, pa šablon zahteva Elementor-ov Post Comments vidžet. Theme Builder i Post Comments vidžet zahtevaju Elementor Pro.

#### Dodavanje Post Comments vidžeta

1. U WordPress administraciji, idite na `Elementor > Theme Builder`.
2. Izaberite Single Post šablon i kliknite `Edit`. Da biste kreirali šablon, kliknite na znak plus pored `Single Post`.
3. Prevucite `Post Comments` vidžet iz panela vidžeta na poziciju gde bi se komentari trebali pojaviti, na primer ispod `Post Content` vidžeta.
4. U `Content` tabu vidžeta, ostavite `Skin` na `Theme Comments` i `Source` na `Current Post`.
5. Kliknite `Publish`. Za novi šablon, dodajte uslov prikaza koji bira objave na koje se primenjuje, i kliknite `Save & Close`.

`Theme Comments` je jedini skin koji vidžet ima. On prikazuje WordPress šablon za komentare, koji FastComments plugin zamenjuje FastComments vidžetom. Sa `Source` postavljenim na `Current Post`, svaka objava prikazuje svoj sopstveni niz komentara. Sa `Source` postavljenim na `Custom`, svaka objava koja koristi šablon prikazuje niz komentara jedne objave koju izaberete.

Otvorite objavljenu objavu da biste proverili rezultat. Dodajte samo jedan Post Comments vidžet u šablon, jer plugin prikazuje jedan vidžet za komentare po stranici.

#### Ako šablon nije primenjen

Single Post šablon se primenjuje samo na objave koje koriste `Default Template` u podešavanjima svoje stranice. Objave postavljene na Canvas, Full Width ili drugi šablon ga ne koriste, čak i ako ispunjavaju uslove prikaza ([Kreiranje Single Post šablona](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).