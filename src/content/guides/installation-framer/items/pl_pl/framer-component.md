Najprostszym sposobem dodania FastComments do Framer jest komponent FastComments. Nie wymaga żadnego kodu i dopasowuje swój rozmiar do wątku komentarzy, więc nie ma stałych wysokości do zarządzania.

1. Otwórz [FastComments na Framer Marketplace](https://www.framer.com/marketplace/components/fastcomments/) i dodaj go do swojego projektu.
2. Przeciągnij komponent na stronę. Aby każdy post na blogu lub inny element CMS miał własny wątek, przeciągnij go zamiast tego na szablon strony kolekcji CMS.
3. Przy zaznaczonym komponencie ustaw **Tenant ID** w panelu właściwości po prawej stronie. Swój Tenant ID znajdziesz pod adresem [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Dodaj domenę swojej witryny do konta FastComments](https://fastcomments.com/auth/my-account/configure-domains), w tym domenę `framer.website` lub `framer.app`, jeśli jej używasz, a następnie opublikuj swoją witrynę.

<div class="screenshot white-bg">
    <div class="title">Właściwości komponentu FastComments</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="Właściwości komponentu FastComments" />
</div>

Płótno Framer pokazuje placeholder dla komponentu. Działający widget widoczny jest w podglądzie oraz na opublikowanej witrynie.

Kod źródłowy komponentu jest dostępny na [GitHub](https://github.com/FastComments/fastcomments-framer), jeśli wolisz wkleić go ręcznie do nowego pliku z kodem.