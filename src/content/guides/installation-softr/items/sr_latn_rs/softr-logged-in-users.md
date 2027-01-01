Isječci koda u ovom vodiču ne povezuju FastComments sa Softr korisničkim nalozima. Posetioci koji su prijavljeni u Softr aplikaciju nisu automatski prijavljeni u FastComments.

Softr dokumentuje `window.logged_in_user` objekat za prilagođeni kod, sa svojstvima `softr_user_email` i `softr_user_full_name`. Ove vrednosti se čitaju u pregledaču i nisu dokaz identiteta posetioca.

Sigurno povezivanje korisničkih naloga zahteva jedinstveno prijavljivanje (SSO) sa payload-om koji je potpisan na serveru. Pogledajte [SSO dokumentaciju](/guide-customizations-and-configuration.html#sso).

Ne stavljajte FastComments API tajni ključ u Custom Code blok. Kod u bloku se šalje pregledaču svakog posetioca stranice.