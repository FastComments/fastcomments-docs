As opções de estilo e do widget são descritas na [Documentação de Personalização](/guide-customizations-and-configuration.html).

As opções definidas em código vão no objeto passado para `window.FastCommentsUI`. As opções que não exigem código podem ser definidas na [Interface de Personalização do Widget](https://fastcomments.com/auth/my-account/customize-widget).

## Fundos Escuros

O widget detecta um fundo de página escuro e alterna para texto claro. Se a detecção não corresponder ao design do site, defina `hasDarkBackground` no código. Veja [Suporte a Fundos Escuros](/guide-customizations-and-configuration.html#has-dark-background).

## CSS Personalizado

O widget é renderizado dentro de um iframe, portanto os arquivos CSS do site Neocities não se aplicam a ele. Adicione estilos para o widget em `Custom CSS` na Interface de Personalização do Widget, ou passe-os com a opção `customCSS`. Veja [Estilização Personalizada](/guide-customizations-and-configuration.html#custom-css).

Para remover os estilos padrão do widget e estilizá-lo a partir de uma base vazia, veja [Desativando Todos os Estilos Padrão](/guide-customizations-and-configuration.html#no-styles).