itslearning je sertifikovan od strane 1EdTech kao LTI Advantage Complete platforma. Sertifikacija pokriva LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0, i Assignment and Grade Services 2.0. Pogledajte [1EdTech sertifikacionu listu za itslearning](https://site.imsglobal.org/certifications?query=itslearning).

itslearning ne dokumentuje LTI Dynamic Registration, tako da se URL za registraciju generisan na FastComments <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">stranici za LTI 1.3 konfiguraciju</a> ne koristi za itslearning. Konekcija se podešava ručno razmenom konfiguracionih vrednosti:

1. Vi zahtevate registraciju od itslearning podrške i dajete im FastComments endpoint-e.
2. itslearning vraća Client ID, Deployment ID, i svoje platformske endpoint-e.
3. FastComments podrška registruje te vrednosti na vašem FastComments nalogu.
4. Sistemski administrator dodaje FastComments aplikaciju pod **Administration** > **Manage apps**.
5. Nastavnici dodaju FastComments u planove kurseva.

Svaka FastComments stavka u kursu dobija svoju nit komentara, ključanu na LTI resource link ID.