Snippets i denne guide forbinder ikke FastComments med Softr-brugerkonti. Besøgende, der er logget ind på Softr-appen, logges ikke automatisk ind på FastComments.

Softr dokumenterer et `window.logged_in_user`-objekt til brugerdefineret kode, med egenskaberne `softr_user_email` og `softr_user_full_name`. Disse værdier læses i browseren og er ikke bevis på den besøgendes identitet.

Sikker forbindelse af brugerkonti kræver single sign-on (SSO) med en payload, der er signeret på en server. Se [SSO-dokumentationen](/guide-customizations-and-configuration.html#sso).

Placér ikke en FastComments API-hemmelighed i en Custom Code-blok. Kode i blokken sendes til browseren hos hver besøgende på siden.