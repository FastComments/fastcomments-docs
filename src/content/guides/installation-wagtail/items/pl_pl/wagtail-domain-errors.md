Widżet może wyświetlić błąd autoryzacji podobny do poniższego:

<div class="screenshot white-bg">
    <div class="title">Brak konfiguracji domeny</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Brak konfiguracji domeny" />
</div>

Ten błąd oznacza, że domena strony nie znajduje się na liście domen dozwolonych dla Twojego konta FastComments.

Dodaj domenę, z której serwowana jest Twoja witryna Wagtail, na [stronie konfiguracji domen](https://fastcomments.com/auth/my-account/configure-domains) swojego konta. Jeśli projekt zawiera kilka witryn w `Settings` → `Sites` lub ma osobną domenę stagingową, dodaj każdą domenę, na której mają być ładowane komentarze.

Widżet działa na `localhost` bez konieczności dodawania go jako domeny.