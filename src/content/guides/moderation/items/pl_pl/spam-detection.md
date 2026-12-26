Domyślnie FastComments jest wyposażony w trenowalny system wykrywania spamu.

W miarę moderowania komentarzy i oznaczania ich jako **Spam**, lub oznaczania komentarzy automatycznie wykrytych jako **Spam** jako **Not Spam**, system wykrywania spamu uczy się na podstawie tych działań, aby dokładniej określać, co ma być spamem.

Komentarze oznaczone jako **Spam** nie będą automatycznie zatwierdzane, więc nie będą widoczne, dopóki nie zostaną wyraźnie oznaczone jako **Not Spam**.

Wykrywanie spamu można wyłączyć na stronie ustawień moderacji komentarzy (Comment Moderation Settings).

### Różne detektory spamu

FastComments obsługuje trzy sposoby wykrywania spamu:

1. Tradycyjny klasyfikator Naïve-Bayes, który jest stale trenowany i współdzielony przez wszystkich najemców (tenant) FastComments.com.
2. Tradycyjny klasyfikator Naïve-Bayes, który jest stale trenowany i **izolowany** dla Twojego najemcy.
3. Użycie LLM (dużego modelu językowego).

Każdy ma dostęp do współdzielonych i izolowanych klasyfikatorów Naïve-Bayes.

Opcja LLM jest dostępna do wyboru na stronie ustawień moderacji komentarzy (Comment Moderation Settings), jeśli korzystasz z planu Flex, który rozlicza się na podstawie użytych tokenów, lub z planu Unlimited, który ją zawiera.

### Współczynnik zaufania

FastComments dostosowuje filtr spamu dla użytkownika na podstawie tego, jak bardzo jest on zaufany na danym serwisie.

Na przykład, jeśli administratorzy przypięli wiele komentarzy danego użytkownika, to prawdopodobnie jest on bardzo wiarygodnym użytkownikiem. Podobnie, jeśli użytkownik jest członkiem serwisu od dłuższego czasu i ma wiele komentarzy, jego współczynnik zaufania również może być wysoki.

### SSO

Komentarze publikowane przez użytkowników SSO mogą być uznane za spam i będą odpowiednio sprawdzane. Wyjątkiem jest sytuacja, gdy użytkownik SSO ma ten sam adres e-mail co użytkownik najemcy posiadający jedno lub więcej z następujących uprawnień:

- Account Owner
- Super Admin
- Comment Moderator Admin

Komentarze użytkowników SSO z tymi uprawnieniami nie będą sprawdzane pod kątem spamu.

### Powtarzające się wiadomości

FastComments wykrywa i blokuje powtarzające się wiadomości. Wykrywa również wiadomości powtarzające się, które są do siebie bardzo podobne, aby zapobiegać spamowi. Nie można tego wyłączyć, ponieważ zapobiega to wykorzystywaniu naszej platformy do nadużyć. Jeśli użytkownik ma wysoki współczynnik zaufania, jest on uwzględniany przy zapobieganiu powtarzającym się wiadomościom.