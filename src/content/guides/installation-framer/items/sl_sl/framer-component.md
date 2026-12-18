Najlažji način za dodajanje FastComments v Framer je komponenta FastComments. Ne zahteva nobene kode in sama prilagodi svojo velikost niti komentarjev, tako da ni treba upravljati z fiksnimi višinami.

1. Odprite [FastComments na Framer Marketplace](https://www.framer.com/marketplace/components/fastcomments/) in jo dodajte svojemu projektu.
2. Povlecite komponento na stran. Če želite, da ima vsaka objava na blogu ali drug element CMS svojo nit komentarjev, jo namesto tega povlecite na predlogo strani zbirke CMS.
3. Z izbrano komponento nastavite **Tenant ID** v plošči lastnosti na desni strani. svoj Tenant ID najdete na [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Dodajte domeno svoje spletnega mesta v svoj FastComments račun](https://fastcomments.com/auth/my-account/configure-domains), vključno z domeno `framer.website` ali `framer.app`, če jo uporabljate, nato pa objavite svoje spletno mesto.

<div class="screenshot white-bg">
    <div class="title">Lastnosti komponente FastComments</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="Lastnosti komponente FastComments" />
</div>

Framer platno prikazuje obojestrsko mesto za komponento. Dejanski pripomoček deluje v predogledu in na objavljenem spletnem mestu.

Izvorna koda komponente je na [GitHub](https://github.com/FastComments/fastcomments-framer), če jo raje želite ročno prilepiti v novo datoteko kode.