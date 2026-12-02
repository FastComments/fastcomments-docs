itslearning aplikacije proširuju meni **Add** kursa, a resursi kreirani pomoću aplikacije mogu se dodati u plan.

#### Dodavanje FastComments u plan

1. Otvorite kurs i kliknite na naslov plana. Ako plan nije na početnoj stranici kursa, pronađite ga pod tabom **Plans**.
2. U sekciji **Resources and activities** kliknite **Add**.
3. Kliknite **Show all** da biste prikazali sve dostupne tipove resursa.
4. Izaberite **FastComments**.
5. U podešavanju **Visibility** plana i u podešavanjima resursa, uključite **Visible for students**.

Resursi dodati sa taba **Resources** kursa umesto iz plana ne dodaju se u plan.

#### Identitet niti

Svaki FastComments resurs ima svoju nit komentara, koja se ključa na LTI resource link ID.

#### Ograničavanje javnog pristupa (preporučeno)

Podrazumevano, podaci komentara FastComments su javno čitljivi. Svako ko može da pogodi URL niti ili API endpoint može da vidi komentare, čak i van itslearning. Za diskusije na kursu, ograničite pregled na korisnike koji pokreću FastComments iz itslearning.

Otvorite svoju <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stranicu za prilagođavanje vidžeta</a> i kreirajte pravilo sa omogućenom opcijom **Require SSO To View Comments**, a zatim postavite bezbednosni nivo na **Secure SSO** kako bi niti mogle da se učitavaju samo putem potpisanog LTI pokretanja.

Pogledajte [Zaštita niti komentara pomoću Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za kompletan vodič, uključujući kako da ograničite pravilo na jedan domen ili stranicu.