Domyślnie widżet prosi odwiedzającego o podanie adresu e-mail przed pierwszym komentarzem. W przypadku księgi gości można to wyłączyć, aby odwiedzający wpisywali się tylko podając imię.

1. Otwórz [interfejs dostosowywania widżetu](https://fastcomments.com/auth/my-account/customize-widget) i utwórz regułę dostosowania.
2. Wpisz `*/guestbook` w polu `URL ID`. Reguła będzie wtedy stosowana tylko do strony księgi gości. Pozostaw pole puste, aby reguła dotyczyła wszystkich stron.
3. W sekcji `Anonymization` włącz opcję `Allow Anonymous Comments`. Pole adresu e-mail stanie się opcjonalne.
4. Aby usunąć pole adresu e-mail, włącz również opcję `Hide Email Inputs`.
5. Zapisz regułę.

Te ustawienia są przechowywane na koncie FastComments i nie są częścią kodu na stronie.

Powiązane ustawienia są opisane w [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon), [Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs) oraz [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label).