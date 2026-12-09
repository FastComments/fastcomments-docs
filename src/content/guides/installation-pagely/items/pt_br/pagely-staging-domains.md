O widget do FastComments carrega apenas em domínios listados na [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains) da sua conta. Adicione todos os domínios em que o site é aberto, incluindo hostnames de produção, staging e preview.

#### URLs de Preview

Um app sem um domínio primário é servido em um subdomínio `*.pressdns.com` no modo preview, e todo o cache é desativado em URLs de preview ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Para testar o FastComments em uma URL de preview, adicione esse hostname na página de configuração de domínios.

#### Sites de Staging

Um site de staging da Pagely é um app separado com seu próprio domínio primário, tipicamente um subdomínio como `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Adicione o domínio de staging na página de configuração de domínios.

O [Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) copia tanto os arquivos quanto o banco de dados, então um site de staging clonado da produção mantém as configurações do plugin FastComments e o token que conecta o plugin à sua conta FastComments. O site de staging carrega as mesmas threads de comentários que a produção, porque o plugin identifica cada thread pelo ID do post do WordPress.

A partir da versão 3.20.0, o plugin detecta que o site está rodando em um endereço diferente daquele em que foi conectado. Ele para de sincronizar comentários e usuários nesse site e exibe um aviso no admin do WordPress com três opções:

- `This is a copy`: a sincronização permanece desativada e os comentários são somente leitura neste site. Use isso para um site de staging.
- `The site moved`: a conexão é movida para este endereço e a sincronização é retomada aqui. O site no endereço antigo para de sincronizar.
- `This is a new site`: o site é desconectado do FastComments e a configuração começa novamente. Os comentários no WordPress são mantidos.

Até que um administrador escolha, os visitantes do site de staging ainda podem postar comentários, e esses comentários aparecem no site de produção. A exceção é um site em que o WordPress reporta um tipo de ambiente diferente de `production`. Os comentários são somente leitura nesse caso antes de uma escolha ser feita. Escolha `This is a copy` após cada clone para um novo endereço de staging.

Para manter um site pausado independentemente do seu endereço, adicione `define('FASTCOMMENTS_SAFE_MODE', true);` ao seu `wp-config.php`. A sincronização permanece desativada e os comentários são somente leitura até que a linha seja removida.

#### Aliases de Domínio

Se o site responde em domínios adicionais configurados no Atomic na aba `Domains` do app ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), como `www.example.com`, adicione cada alias também na página de configuração de domínios.