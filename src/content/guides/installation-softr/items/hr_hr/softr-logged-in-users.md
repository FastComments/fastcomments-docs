Isječci u ovom vodiču ne povezuju FastComments s Softr korisničkim računima. Posjetitelji koji su prijavljeni u Softr aplikaciju nisu automatski prijavljeni u FastComments.

Softr dokumentira objekt `window.logged_in_user` za prilagođeni kod, sa svojstvima `softr_user_email` i `softr_user_full_name`. Te se vrijednosti čitaju u pregledniku i nisu dokaz identiteta posjetitelja.

Sigurno povezivanje korisničkih računa zahtijeva jedinstvenu prijavu (SSO) s payloadom koji je potpisan na poslužitelju. Pogledajte [SSO dokumentaciju](/guide-customizations-and-configuration.html#sso).

Ne stavljajte FastComments API tajnu u Custom Code blok. Kod u bloku šalje se u preglednik svakog posjetitelja stranice.