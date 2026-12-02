itslearning er certificeret af 1EdTech som en LTI Advantage Complete-platform. Certificeringen dækker LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0 og Assignment and Grade Services 2.0. Se [1EdTech-certificeringslisten for itslearning](https://site.imsglobal.org/certifications?query=itslearning).

itslearning dokumenterer ikke LTI Dynamic Registration, så registrerings-URL'en, der genereres på FastComments <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">LTI 1.3-konfigurationssiden</a>, bruges ikke til itslearning. Forbindelsen oprettes manuelt ved at udveksle konfigurationsværdier:

1. Du anmoder om registreringen hos itslearning-support og giver dem FastComments-endpoints.
2. itslearning returnerer et Client ID, et Deployment ID og deres platformsendpoints.
3. FastComments-support registrerer disse værdier på din FastComments-konto.
4. En systemadministrator tilføjer FastComments-appen under **Administration** > **Manage apps**.
5. Lærere tilføjer FastComments til kursusplaner.

Hvert FastComments-element i et kursus får sin egen kommentartråd, nøglet på LTI resource link ID'et.