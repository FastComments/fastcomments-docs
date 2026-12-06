Proces konfiguracji White Labeling wygląda następująco:

1. Wybierz sposób rozliczania.
   1. W przypadku FastComments Plus lub Pro płacisz stałą kwotę za określoną liczbę white labelowanych tenantów.
   2. W przypadku FastComments Flex płacisz za każdego tenanta oraz za jego użycie.
   3. W obu przypadkach samodzielnie ustawiasz limity każdego tenanta.
      1. Limity mogą być dostosowywane indywidualnie dla każdego tenanta. Dodatkowo, jeśli zaktualizujesz pakiety, które sprzedajesz, możesz to zrobić bez zakłócania cen już oferowanych istniejącym klientom.
2. Zapoznaj się z terminologią FastComments.com:
   1. `Tenant` to "klient".
   2. `TenantUser` to administrator z zestawem uprawnień w ramach `Tenant`.
   3. `TenantPackage` to pakiet z zestawem limitów i cen dostępnych dla `Tenant`.
3. Zintegruj się z naszym [API](/guide-api.html) lub użyj [skryptów](https://github.com/FastComments/fastcomments-code-examples/tree/master/white-labeling), aby dołączać tenantów.