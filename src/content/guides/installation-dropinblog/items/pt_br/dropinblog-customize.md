As opções de estilo e widget são descritas na [Documentação de Personalização](/guide-customizations-and-configuration.html).

As opções definidas em código vão no objeto dentro de `window.fcConfigs` no Smart Snippet, ao lado de `tenantId`. As opções que não exigem código podem ser definidas na [UI de Personalização do Widget](https://fastcomments.com/auth/my-account/customize-widget), sem editar o snippet.

## Fundos Escuros

O widget detecta um fundo de página escuro e alterna para texto claro. Se a detecção não corresponder ao design do blog, defina `hasDarkBackground` no código. Veja [Suporte a Fundos Escuros](/guide-customizations-and-configuration.html#has-dark-background).

## CSS Personalizado

O widget é renderizado dentro de um iframe, portanto as configurações de design do blog no DropInBlog e o CSS do seu site não se aplicam a ele. Adicione estilos para o widget em `Custom CSS` na UI de Personalização do Widget, ou passe-os com a opção `customCSS`. Veja [Estilização Personalizada](/guide-customizations-and-configuration.html#custom-css).