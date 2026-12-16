Domyślnie widżet prosi odwiedzającego o adres e-mail przed pierwszym komentarzem. W przypadku księgi gości można to wyłączyć, aby odwiedzający wpisywali się tylko imieniem.

1. Otwórz [interfejs dostosowywania widżetu](https://fastcomments.com/auth/my-account/customize-widget) i utwórz regułę dostosowania.
2. Wpisz `guestbook` w polu `URL ID`. Reguła będzie wtedy dotyczyć tylko widżetu, którego `urlId` to `guestbook`. Pozostaw pole puste, aby reguła dotyczyła każdej strony.
3. W sekcji `Anonymization` włącz `Allow Anonymous Comments`. Pole e-mail stanie się opcjonalne.
4. Aby usunąć pole e-mail, włącz również `Hide Email Inputs`.
5. Zapisz regułę.

Te ustawienia są przechowywane na koncie FastComments i nie są częścią kodu na stronie.

Powiązane ustawienia opisano w [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon), [Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs) oraz [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label).