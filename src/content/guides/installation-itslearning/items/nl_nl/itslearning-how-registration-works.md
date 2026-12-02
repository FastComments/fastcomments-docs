itslearning is gecertificeerd door 1EdTech als een LTI Advantage Complete platform. De certificering omvat LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0, en Assignment and Grade Services 2.0. Zie de [1EdTech certificeringslijst voor itslearning](https://site.imsglobal.org/certifications?query=itslearning).

itslearning documenteert LTI Dynamic Registration niet, dus de registratie-URL die wordt gegenereerd op de FastComments <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">LTI 1.3 Configuratiepagina</a> wordt niet gebruikt voor itslearning. De verbinding wordt handmatig opgezet door configuratiewaarden uit te wisselen:

1. Je vraagt de registratie aan bij de support van itslearning en geeft hen de FastComments endpoints.
2. itslearning geeft een Client ID, een Deployment ID, en de platform-endpoints terug.
3. FastComments support registreert deze waarden op je FastComments account.
4. Een systeembeheerder voegt de FastComments app toe onder **Administration** > **Manage apps**.
5. Docenten voegen FastComments toe aan cursusplannen.

Elk FastComments item in een cursus krijgt zijn eigen commentaardraad, gekoppeld aan de LTI resource link ID.