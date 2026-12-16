Stylowanie i opcje widżetu są opisane w [Dokumentacji Dostosowywania](/guide-customizations-and-configuration.html).

Opcje ustawiane w kodzie umieszcza się w obiekcie przekazywanym do `window.FastCommentsUI`. Opcje, które nie wymagają kodu, można ustawić w [Interfejsie Dostosowywania Widżetu](https://fastcomments.com/auth/my-account/customize-widget).

## Ciemne Tła

Widżet wykrywa ciemne tło strony i przełącza się na jasny tekst. Jeśli wykrywanie nie odpowiada projektowi witryny, ustaw `hasDarkBackground` w kodzie. Zobacz [Obsługa Ciemnych Tł](/guide-customizations-and-configuration.html#has-dark-background).

## Niestandardowy CSS

Widżet renderuje się wewnątrz iframe, więc pliki CSS witryny Neocities nie mają do niego zastosowania. Dodaj style dla widżetu w sekcji `Custom CSS` w Interfejsie Dostosowywania Widżetu lub przekaż je za pomocą opcji `customCSS`. Zobacz [Niestandardowe Stylowanie](/guide-customizations-and-configuration.html#custom-css).

Aby usunąć domyślne style widżetu i stylować go od podstaw, zobacz [Wyłączanie Wszystkich Domyślnych Stylów](/guide-customizations-and-configuration.html#no-styles).