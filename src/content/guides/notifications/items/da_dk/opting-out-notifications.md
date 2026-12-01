Notifikationer kan fravælges på flere måder. Hvis din konto administreres af FastComments.com og ikke via SSO, kan du konfigurere dine
notifikationer via [Notifikationsindstillingssiden](https://fastcomments.com/auth/my-account/edit-notifications).

Her kan du konfigurere notifikationer for svar på kommentarer og omtale, notifikationsfrekvens (hvert minut, hver time eller dagligt), frekvens for abonnementsnotifikationer (hvert minut, hver time eller dagligt) samt alle notifikationer generelt. Hvis du er site-administrator eller moderator, har du også en separat indstilling **Admin Notification Frequency**, der styrer, hvor ofte du modtager e-mails om nye kommentarer på dit site (standard er hver time), samt muligheden for at konfigurere frekvensen for Digest-e-mails.

Hvis et sideabonnement sender dig mange e-mails, sender vi dig højst én gang om ugen en e-mail, hvor vi spørger, om du stadig ønsker den frekvens. Linket i den e-mail fører dig til Notifikationsindstillingssiden, hvor du kan ændre det. For brugere, der administreres via SSO, åbner linket en side, hvor de kan ændre frekvensen for hvert af deres sideabonnementer eller framelde en side uden en FastComments.com-konto.

Derudover indeholder hver e-mail et framelde-link. For notifikationer om svar på kommentarer indeholder e-mailen et link til at **framlede notifikationer for den pågældende kommentar**.

Notifikationer indeholder også et framelde-link til at slå dem fra samt de relevante e-mail-headere.

Framelde-links i e-mails kan fjernes på anmodning for en given tenant. Derudover kan linket tilpasses pr. domæne på [Mine domæner](https://fastcomments.com/auth/my-account/configure-domains)-siden under **Show Advanced Options**, eller med `footerUnsubscribeURL` i [DomainConfig](/guide-api.html#domain-config-structure). SSO-brugere sendes direkte til den URL. Andre brugere, såsom gæstekommentatorer, frameldeles først af FastComments og omdirigeres derefter dertil, så bekræftelsen kan vises på dit eget site.