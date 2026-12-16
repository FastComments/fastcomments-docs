Por padrão, o widget solicita ao visitante um endereço de e-mail antes do primeiro comentário. Para um livro de visitas (guestbook), isso pode ser desativado para que os visitantes assinem apenas com um nome.

1. Abra a [UI de Personalização do Widget](https://fastcomments.com/auth/my-account/customize-widget) e crie uma regra de personalização.
2. Insira `guestbook` no campo `URL ID`. A regra então se aplica apenas ao widget cujo `urlId` seja `guestbook`. Deixe o campo vazio para aplicar a regra a todas as páginas.
3. Em `Anonymization`, ative `Allow Anonymous Comments`. O campo de e-mail se torna opcional.
4. Para remover o campo de e-mail, ative também `Hide Email Inputs`.
5. Salve a regra.

Essas configurações são armazenadas na conta do FastComments e não fazem parte do código na página.

Configurações relacionadas são descritas em [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon), [Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs) e [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label).