Cole o código a seguir na caixa de código de incorporação e clique em **Avançar** e **Inserir**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Código do FastComments para Google Sites'; code-example-end]

Altere os dois valores destacados para cada página:

- `urlId` identifica o tópico de comentários. Use um valor diferente em cada página, por exemplo `'about-page'` ou `'contact-page'`. Páginas que usam o mesmo `urlId` exibem o mesmo tópico.
- `url` é o endereço publicado da página. Ele é usado para links para a página, por exemplo em e-mails de notificação.

O Google Sites executa o código de incorporação em um frame separado servido de um domínio do Google, não no endereço da página do seu site. Sem `urlId`, o widget usa o endereço desse frame, que muda entre carregamentos de página, então o tópico não seria encontrado novamente. Defina `urlId` em cada incorporação.