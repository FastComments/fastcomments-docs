Widżet może wyświetlić błąd autoryzacji podobny do poniższego:

<div class="screenshot white-bg">
    <div class="title">Brak konfiguracji domeny</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Brak konfiguracji domeny" />
</div>

Ten błąd oznacza, że domena strony nie znajduje się na liście domen dozwolonych dla Twojego konta FastComments.

Dodaj każdą domenę, na której mają ładować się komentarze, na [stronie konfiguracji domen](https://fastcomments.com/auth/my-account/configure-domains) swojego konta:

- Opublikowany adres, który ma postać `your-app.lovable.app`. Obszary robocze w planach Business i Enterprise mogą używać adresów w formie `app-name.workspace-subdomain.lovable.app`.
- Twoja domena niestandardowa, jeśli aplikacja ją posiada. Lovable oferuje domeny niestandardowe w planach płatnych. Gdy domena niestandardowa jest ustawiona jako domena główna, adres `lovable.app` oraz pozostałe domeny aplikacji przekierowują do niej.
- Podgląd, jeśli widżet ma się tam również ładować. Podgląd ma własny adres. Otwórz podgląd w nowej karcie i skopiuj nazwę hosta z paska adresu przeglądarki.

Dodaj pełną nazwę hosta, łącznie z częścią przed `lovable.app`. Nie dodawaj samego `lovable.app`, ponieważ na tej samej domenie publikowane są aplikacje innych użytkowników Lovable.

Jeśli zmienisz subdomenę URL w ustawieniach projektu Lovable, opublikowana aplikacja przeniesie się na nowy adres `lovable.app`. Dodaj nowy adres do swojego konta FastComments.