itslearning je certificiran od strane 1EdTech kao LTI Advantage Complete platforma. Certifikacija pokriva LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0 te Assignment and Grade Services 2.0. Pogledajte [1EdTech certifikacijski popis za itslearning](https://site.imsglobal.org/certifications?query=itslearning).

itslearning ne dokumentira LTI Dynamic Registration, pa se URL za registraciju generiran na FastComments <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">LTI 1.3 stranici za konfiguraciju</a> ne koristi za itslearning. Veza se postavlja ručno razmjenom konfiguracijskih vrijednosti:

1. Zatražite registraciju od itslearning podrške i dostavite im FastComments endpointe.
2. itslearning vraća Client ID, Deployment ID i svoje platformske endpointe.
3. FastComments podrška registrira te vrijednosti na vašem FastComments računu.
4. Sistemski administrator dodaje FastComments aplikaciju pod **Administration** > **Manage apps**.
5. Nastavnici dodaju FastComments u planove tečajeva.

Svaka FastComments stavka u tečaju dobiva vlastitu nit komentara, ključanu na LTI resource link ID.