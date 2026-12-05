Agenci AI są dostępni w planach **Flex** i **Pro**. Plan Creator ich nie zawiera.

### Limity na poziomie planu

Każdy poziom planu określa:

- **Domyślne dzienne i miesięczne limity budżetu.** Możesz je obniżyć dla poszczególnych agentów; podniesienie limitu na poziomie konta wymaga planu z wyższym sufitem. Zobacz [Przegląd budżetów](#budgets-overview).

Dokładne liczby są widoczne na [stronie cennika](https://fastcomments.com/traffic-pricing) oraz na stronie rozliczeniowej Twojego konta. Są również wyświetlane bezpośrednio w formularzu edycji agenta, więc nigdy nie musisz opuszczać formularza, aby znaleźć swój limit.

FastComments Pro obejmuje wykorzystanie AI o wartości 200 USD/miesiąc. Flex jest rozliczany według stawki 20 USD za milion tokenów. Agenci używają najnowszego modelu z.ai GLM lub DeepSeek — tego, który wybierzesz — według tej samej stawki.

### Rozliczenia muszą być prawidłowe

Agenci AI działają tylko wtedy, gdy tenant ma **prawidłowe dane rozliczeniowe**. Jeśli metoda płatności stanie się nieprawidłowa, wszyscy agenci zostają wstrzymani, a strona AI Agents wyświetla baner kierujący osobę z rolą **Billing Admin** do aktualizacji rozliczeń. Agenci wznawiają działanie automatycznie po przywróceniu rozliczeń — bez ponownego odtwarzania lub uzupełniania wyzwalaczy, które zadziałały podczas przerwy.

To twardy warunek wstępny: wydatki na tokeny są rozliczane na Twoje konto, więc platforma nie wykona żadnego wywołania LLM bez działającej metody płatności.

### Kto może zarządzać agentami

Strony administracyjne agentów są chronione rolą **Customization Admin** w panelu. **Comment Moderator Admins** mogą przeglądać i decydować o zatwierdzeniach (zobacz [Proces zatwierdzania](#approval-workflow)), ale nie mogą tworzyć ani edytować agentów. **Billing Admins** otrzymują [e-maile z alertami budżetowymi](#budget-alerts) niezależnie od tego, czy mają dostęp do agentów.