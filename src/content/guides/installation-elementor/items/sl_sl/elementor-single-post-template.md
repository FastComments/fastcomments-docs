Predloga za en objavo (Single Post), ustvarjena v Elementorjevem Theme Builderju, nadomesti predlogo teme za objave, na katere se nanaša. Sekcija za komentarje teme ni del Elementorjeve predloge, zato predloga potrebuje Elementorjev pripomoček Post Comments. Theme Builder in pripomoček Post Comments zahtevata Elementor Pro.

#### Dodajanje pripomočka Post Comments

1. V WordPress administraciji pojdite na `Elementor > Theme Builder`.
2. Izberite predlogo Single Post in kliknite `Edit`. Za ustvarjanje predloge kliknite znak plus poleg `Single Post`.
3. Pripomoček `Post Comments` povlecite iz panela pripomočkov na mesto, kjer naj se komentarji prikažejo, na primer pod pripomoček `Post Content`.
4. V zavihku `Content` pripomočka pustite `Skin` nastavljen na `Theme Comments` in `Source` nastavljen na `Current Post`.
5. Kliknite `Publish`. Za novo predlogo dodajte pogoj prikaza, ki izbere objave, na katere se nanaša, in kliknite `Save & Close`.

`Theme Comments` je edina koža, ki jo ima pripomoček. Izpiše WordPressovo predlogo za komentarje, ki jo vtičnik FastComments zamenja s pripomočkom FastComments. Ko je `Source` nastavljen na `Current Post`, vsaka objava prikaže svojo nit komentarjev. Ko je `Source` nastavljen na `Custom`, vsaka objava, ki uporablja predlogo, prikaže nit tiste ene objave, ki jo izberete.

Odprite objavljeno objavo, da preverite rezultat. V predlogo dodajte samo en pripomoček Post Comments, ker vtičnik prikaže en pripomoček za komentarje na stran.

#### Če predloga ni uporabljena

Predloga Single Post velja samo za objave, ki v nastavitvah strani uporabljajo `Default Template`. Objave, nastavljene na Canvas, Full Width ali drugo predlogo, je ne uporabljajo, tudi če ustrezajo pogojem prikaza ([Ustvarjanje predloge Single Post](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).