Po zakończeniu konfiguracji FastComments komentarze nie są już przesyłane do WordPressa. Widget wysyła każdy komentarz z przeglądarki odwiedzającego do FastComments, gdzie jest sprawdzany pod kątem spamu przed wyświetleniem.

#### Natywne punkty końcowe komentarzy WordPressa

Wtyczka blokuje dwa natywne sposoby przesyłania komentarza do WordPressa. Żądania do `wp-comments-post.php` oraz tworzenie komentarzy przez WordPress REST API są odrzucane odpowiedzią `403`. Boty publikujące bezpośrednio na tych punktach końcowych nie dodają już wierszy do tabeli `wp_comments`.

Wtyczki antyspamowe filtrujące natywny formularz komentarzy WordPressa, takie jak Akismet, nie sprawdzają komentarzy publikowanych przez FastComments. Filtrowanie spamu jest zamiast tego realizowane przez FastComments.

#### Komentarze zaimportowane z WordPressa

Import podczas konfiguracji zachowuje status, jaki każdy komentarz miał w WordPressie:

- Komentarze oznaczone w WordPressie jako spam są importowane jako spam i pozostają ukryte.
- Komentarze oczekujące na moderację są importowane jako niezatwierdzone i pozostają ukryte.
- Komentarze w koszu nie są importowane.

#### Wykrywanie spamu

Wykrywanie spamu jest domyślnie włączone i uruchamia się przy publikacji komentarza. Komentarz wykryty jako spam jest ukrywany, dopóki moderator nie oznaczy go jako `Not Spam`. Komentarze administratorów i moderatorów nie są sprawdzane.

Detektor uczy się na podstawie moderacji. Oznaczenie komentarza jako `Spam` lub oznaczenie wykrytego komentarza jako `Not Spam` trenuje go. Ustawienie `Spam Filter` wybiera, który detektor jest używany:

- `Naïve Bayes (Shared)`: klasyfikator trenowany przez wszystkie konta FastComments.
- `Naïve Bayes (Isolated)`: klasyfikator trenowany wyłącznie na podstawie działań moderacyjnych w Twoim koncie.
- `LLM`: duży model językowy. Ta opcja jest dostępna w planie Flex, gdzie jest rozliczana według użytych tokenów, oraz w planie Unlimited, gdzie jest wliczona.

FastComments przechowuje również współczynnik zaufania dla każdego komentującego w witrynie, oparty na czynnikach takich jak czas komentowania, liczba komentarzy oraz to, czy ich komentarze były przypinane. Filtr spamu jest mniej rygorystyczny dla komentujących z wysokim współczynnikiem zaufania.

Detektory i współczynnik zaufania są opisane w [Spam Detection](/guide-moderation.html#spam-detection).

#### Ustawienia przy dużej ilości spamu

Następujące ustawienia znajdują się na stronie [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Block Spam` odrzuca komentarz wyglądający na spam i prosi komentującego o jego zmianę. Komentarz nie jest zapisywany i nie trafia do kolejki moderacji.
- `How to Handle Repeat Comments` pozwala na akceptowanie powtarzających się komentarzy, blokowanie ich lub oznaczanie ich jako spam i wstrzymywanie do moderacji.
- `Only Auto Approve Verified Comments` ukrywa komentarze od komentujących, którzy nie zweryfikowali adresu e-mail, dopóki moderator ich nie zatwierdzi.
- `Automatically Remove Unverified Comments` usuwa komentarze, które po wybranym przez Ciebie okresie nadal nie zostały zweryfikowane. Niezweryfikowane komentarze zatwierdzone przez moderatora są zachowywane.
- `Automatically Send Profane Comments to Spam` ukrywa komentarze pasujące do czarnej listy słów i oznacza je jako spam, zamiast maskować dopasowane słowa.

#### Spam a pamięć podręczna strony

Komentarze są ładowane przez widget w przeglądarce i nie są częścią HTML-a cache'owanego przez WP Engine. Komentarz oznaczony jako spam lub usunięty znika ze strony bez czyszczenia pamięci podręcznej.