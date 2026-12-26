Agenci AI są dostępni w planach **Flex**, **Pro** i **Unlimited** oraz w planach **Plus** i **Business** dla kont, które je posiadają. Plany Creators i Mini ich nie zawierają.

### Limity na poziomie planu

Każdy poziom planu określa:

- **Domyślne limity budżetu dziennego i miesięcznego.** Możesz je obniżyć dla każdego agenta; podniesienie limitu na poziomie konta wymaga planu z wyższym sufitem. Zobacz [Przegląd budżetów](#budgets-overview).

Dokładne liczby są widoczne na [stronie cennika](https://fastcomments.com/traffic-pricing) oraz na stronie rozliczeniowej Twojego konta. Są również wyświetlane bezpośrednio w formularzu edycji agenta, więc nie musisz opuszczać formularza, aby znaleźć swój limit.

FastComments Pro i FastComments Business obejmują wykorzystanie AI o wartości 200 USD/mies., a FastComments Plus obejmuje 50 USD/mies. FastComments Unlimited nie ma limitu wykorzystania AI ani liczby agentów. Flex jest rozliczany według stawki 20 USD za milion tokenów. Agenci korzystają z najnowszego modelu z.ai GLM lub DeepSeek, w zależności od tego, który wybierzesz, w tej samej stawce.

### Rozliczenia muszą być ważne

Agenci AI działają tylko wtedy, gdy najemca ma **ważne dane rozliczeniowe w pliku**. Jeśli metoda płatności stanie się nieprawidłowa, wszyscy agenci są wstrzymywani, a strona AI Agents wyświetla baner kierujący osobę z rolą **Billing Admin** do aktualizacji rozliczeń. Agenci wznawiają działanie samodzielnie po przywróceniu rozliczeń - bez ponownego odtwarzania lub uzupełniania wyzwalaczy, które zostały uruchomione podczas przerwy.

Jest to twardy warunek wstępny: wydatki na tokeny są rozliczane na Twoje konto, więc platforma nie wyśle żadnego wywołania LLM bez działającej metody płatności.

### Kto może zarządzać agentami

Strony administracyjne agentów są chronione rolą pulpitu **Customization Admin**. **Comment Moderator Admins** mogą przeglądać i decydować o zatwierdzeniach (zobacz [Przepływ zatwierdzania](#approval-workflow)), ale nie mogą tworzyć ani edytować agentów. **Billing Admins** otrzymują [e-maile z alertami budżetu](#budget-alerts) niezależnie od tego, czy mają dostęp do agentów.