Cada página tem seu próprio tópico de comentários. Por padrão, o widget identifica o tópico pela URL da página, então o mesmo código pode ser colado em mais de uma página personalizada.

Alterar o slug da página ou conectar um domínio personalizado ao site muda a URL da página. A página então exibe um novo tópico vazio. Para manter o mesmo tópico quando a URL mudar, defina `urlId` com um valor fixo:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'Código FastComments Podpage com um ID de Tópico Fixo'; code-example-end]

Use um valor de `urlId` diferente em cada página. Páginas com o mesmo valor exibem os mesmos comentários. Defina o valor antes que a página receba comentários, porque comentários deixados sob a URL da página não aparecem sob um novo `urlId`.

Consulte a [documentação do urlId](/guide-customizations-and-configuration.html#url-id) para mais informações.