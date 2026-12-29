Stylowanie i opcje widżetu są opisane w [Dokumentacji Dostosowywania](/guide-customizations-and-configuration.html).

Opcje ustawiane w kodzie umieszcza się w obiekcie wewnątrz `window.fcConfigs` w Smart Snippet, obok `tenantId`. Opcje, które nie wymagają kodu, można ustawić w [interfejsie dostosowywania widżetu](https://fastcomments.com/auth/my-account/customize-widget), bez edycji snippetu.

## Ciemne tła

Widżet wykrywa ciemne tło strony i przełącza się na jasny tekst. Jeśli wykrywanie nie pasuje do wyglądu bloga, ustaw `hasDarkBackground` w kodzie. Zobacz [Obsługa ciemnych teł](/guide-customizations-and-configuration.html#has-dark-background).

## Niestandardowy CSS

Widżet renderuje się wewnątrz iframe, więc ustawienia wyglądu bloga w DropInBlog oraz CSS Twojej strony nie mają na niego wpływu. Dodaj style dla widżetu w sekcji `Custom CSS` w interfejsie dostosowywania widżetu lub przekaż je za pomocą opcji `customCSS`. Zobacz [Niestandardowe stylowanie](/guide-customizations-and-configuration.html#custom-css).