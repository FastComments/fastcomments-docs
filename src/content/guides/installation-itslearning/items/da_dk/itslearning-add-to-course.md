itslearning apps udvider **Tilføj**-menuen på et kursus, og ressourcer oprettet med en app kan tilføjes til en plan.

#### Tilføj FastComments til en plan

1. Åbn kurset og klik på planens titel. Hvis planen ikke er på kursusforsiden, kan du finde den under fanen **Planer**.
2. I sektionen **Ressourcer og aktiviteter** skal du klikke på **Tilføj**.
3. Klik på **Vis alle** for at få vist alle de ressource­typer, du har adgang til.
4. Vælg **FastComments**.
5. I planens indstilling **Synlighed** og i ressourcens indstillinger skal du aktivere **Synlig for studerende**.

Ressourcer, der tilføjes fra kursusfanen **Ressourcer** i stedet for fra en plan, bliver ikke tilføjet til en plan.

#### Trådidentitet

Hver FastComments-ressource har sin egen kommentartråd, som knyttes til LTI resource link-ID'et.
#### Begræns offentlig adgang (anbefalet)

Som standard kan FastComments-kommentardata læses offentligt. Alle, der kan gætte en tråds URL eller API-endpoint, kan se dens kommentarer, også uden for itslearning. For kursusdiskussioner bør du begrænse visningen til brugere, der starter FastComments fra itslearning.

Åbn din <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">side til widgettilpasning</a> og opret en regel med **Require SSO To View Comments** aktiveret, og indstil derefter sikkerhedsniveauet til **Secure SSO**, så tråde kun kan indlæses via den signerede LTI-launch.

Se [Beskyttelse af kommentartråde med Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) for en komplet gennemgang, herunder hvordan du afgrænser reglen til et enkelt domæne eller en enkelt side.