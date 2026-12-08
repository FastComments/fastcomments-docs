Ustawienia wtyczki znajdują się w `System > Manage > Plugins > Content - FastComments`. Moduły korzystają z Tenant ID, regionu oraz ustawień SSO wtyczki, więc jest to jedyne miejsce, gdzie trzeba je wprowadzić.

<div class="screenshot white-bg">
    <div class="title">Ustawienia wtyczki</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Ustawienia wtyczki" />
</div>

## Zakładka Plugin

| Ustawienie | Opis |
|---|---|
| **Tenant ID** | Twój FastComments Tenant ID, z [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Wymagane. |
| **API Secret** | Z tej samej strony. Potrzebne do Secure SSO, synchronizacji stron i adresów e-mail autorów. |
| **Data Region** | **United States** dla kont na fastcomments.com, **European Union** dla kont na eu.fastcomments.com. **Custom** pokazuje pola CDN URL i Site URL dla dedykowanego wdrożenia. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments lub Image Chat. Zobacz Commenting Styles. |
| **Comment Counts in Listings** | Pokazuje liczbę komentarzy każdego artykułu w widokach kategorii, bloga, wyróżnionych i archiwum. |

## Zakładka Where to Show

| Ustawienie | Opis |
|---|---|
| **Who Sees Comments** | Poziom dostępu do wyświetlania, jakiego odwiedzający potrzebuje, aby widzieć komentarze i ich liczbę. Domyślnie Public. |
| **Categories** | Wszystkie kategorie, tylko wybrane kategorie lub wszystkie oprócz wybranych. Podkategorie nie są uwzględniane automatycznie. |

Użyj **Who Sees Comments**, aby ograniczyć komentarze do grupy użytkowników. Własne ustawienie **Access** wtyczki, w prawej kolumnie, musi pozostać ustawione na Public, ponieważ webhooki FastComments docierają do witryny jako gość.

Każdy artykuł może nadpisać te reguły w swojej zakładce FastComments w edytorze artykułu. Zobacz Per-Article Settings.

## Identyfikatory wątków

Wątek komentarzy każdego artykułu jest identyfikowany jako `joomla-article-<id>`, wykorzystując numeryczny identyfikator artykułu, dzięki czemu wątek pozostaje ten sam przy zmianie tytułu, aliasu lub kategorii artykułu. Adres URL strony wysyłany z wątkiem to kanoniczny adres URL artykułu, bez parametrów śledzących, takich jak `utm_source`.

<sup>Uwaga!</sup> Widżet komentarzy wyświetla się tylko w widoku pojedynczego artykułu. Widoki kategorii, bloga, wyróżnionych i archiwum pokazują liczbę komentarzy, gdy opcja **Comment Counts in Listings** jest włączona.