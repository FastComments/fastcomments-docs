itslearning jest certyfikowane przez 1EdTech jako platforma LTI Advantage Complete. Certyfikacja obejmuje LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0 oraz Assignment and Grade Services 2.0. Zobacz [listę certyfikacji 1EdTech dla itslearning](https://site.imsglobal.org/certifications?query=itslearning).

itslearning nie dokumentuje LTI Dynamic Registration, więc adres URL rejestracji wygenerowany na stronie <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">LTI 1.3 Configuration page</a> FastComments nie jest używany dla itslearning. Połączenie jest konfigurowane ręcznie poprzez wymianę wartości konfiguracyjnych:

1. Zwracasz się do wsparcia itslearning o rejestrację i przekazujesz im punkty końcowe FastComments.
2. itslearning zwraca Client ID, Deployment ID oraz swoje punkty końcowe platformy.
3. Wsparcie FastComments rejestruje te wartości na Twoim koncie FastComments.
4. Administrator systemu dodaje aplikację FastComments w sekcji **Administration** > **Manage apps**.
5. Nauczyciele dodają FastComments do planów kursów.

Każdy element FastComments w kursie otrzymuje własny wątek komentarzy, powiązany z identyfikatorem LTI resource link ID.