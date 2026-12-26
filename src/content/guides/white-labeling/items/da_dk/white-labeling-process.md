Processen for opsætning af White Labeling er som følger:

1. Vælg hvordan fakturering skal håndteres.
   1. Med FastComments Pro, Plus eller Business betaler du et fast beløb for op til et bestemt antal white labeled tenants. Med FastComments Unlimited betaler du et fast beløb for et vilkårligt antal af dem.
   2. Med FastComments Flex betaler du for hver tenant og den pågældende tenants forbrug.
   3. Du sætter grænserne for hver tenant i begge tilfælde.
      1. Grænser kan tilpasses pr. tenant. Derudover kan du, hvis du opdaterer de pakker, du sælger, gøre det uden at forstyrre de priser, du allerede har givet til eksisterende kunder.
2. Bliv fortrolig med FastComments.com-terminologien:
   1. `Tenant` er en "kunde".
   2. `TenantUser` er en administrator med et sæt rettigheder i `Tenant`.
   3. `TenantPackage` er en pakke med et sæt grænser og prissætning, der er tilgængelig for en `Tenant`.
3. Integrér med vores [API](/guide-api.html) eller brug [scripts](https://github.com/FastComments/fastcomments-code-examples/tree/master/white-labeling) til at on-boarde tenants.