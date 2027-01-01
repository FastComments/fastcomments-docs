Delčki kode v tem vodniku ne povežejo FastComments z uporabniškimi računi Softr. Obiskovalci, ki so prijavljeni v aplikacijo Softr, niso samodejno prijavljeni v FastComments.

Softr dokumentira objekt `window.logged_in_user` za prilagojeno kodo, z lastnostma `softr_user_email` in `softr_user_full_name`. Te vrednosti se berejo v brskalniku in niso dokaz identitete obiskovalca.

Varno povezovanje uporabniških računov zahteva enotno prijavo (SSO) z vsebino, ki je podpisana na strežniku. Glejte [SSO dokumentacijo](/guide-customizations-and-configuration.html#sso).

Ne vstavljajte API skrivnosti FastComments v blok Custom Code. Koda v bloku se pošlje brskalniku vsakega obiskovalca strani.