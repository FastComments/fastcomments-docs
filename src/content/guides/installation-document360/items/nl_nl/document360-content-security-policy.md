Document360 heeft een optionele Content Security Policy (CSP)-instelling die beperkt welke externe bronnen de knowledge base-site kan laden. Als deze is ingeschakeld, voeg dan de FastComments-domeinen toe aan het beleid. Als deze niet is ingeschakeld, is geen wijziging nodig.

1. Ga in de Knowledge base portal naar `Settings` > `Knowledge base site` > `Security`.
2. Voeg `https://cdn.fastcomments.com` toe aan het veld `Script source`.
3. Voeg `https://fastcomments.com` toe aan het veld `Frame source`.
4. Klik op `Save`.

Scheid meerdere domeinen in een veld met komma's.

Gebruik voor FastComments-accounts in de EU-regio `https://cdn-eu.fastcomments.com` en `https://eu.fastcomments.com` in plaats daarvan.

Als de widget niet verschijnt, open dan de browser developer console op een artikelpagina en controleer op berichten die `Content-Security-Policy` vermelden.