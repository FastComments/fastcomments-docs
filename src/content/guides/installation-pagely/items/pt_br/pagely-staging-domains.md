O widget do FastComments carrega apenas em domínios listados na [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains) da sua conta. Adicione todos os domínios em que o site é aberto, incluindo hostnames de produção, staging e preview.

#### URLs de Preview

Um app sem um domínio primário é servido em um subdomínio `*.pressdns.com` no modo preview, e todo o cache é desativado nas URLs de preview ([Entendendo o Modo Preview](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Para testar o FastComments em uma URL de preview, adicione esse hostname na página de configuração de domínios.

#### Sites de Staging

Um site de staging da Pagely é um app separado com seu próprio domínio primário, geralmente um subdomínio como `staging.example.com` ([Criando um Ambiente de Staging](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Adicione o domínio de staging na página de configuração de domínios.

O [Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) copia tanto os arquivos quanto o banco de dados, então um site de staging clonado da produção mantém as configurações do plugin FastComments. O site de staging então usa a mesma conta do FastComments e carrega as mesmas threads de comentários que a produção, porque o plugin identifica cada thread pelo ID do post do WordPress. Comentários postados no staging aparecem no site de produção. Remova os comentários de teste na página de moderação do FastComments após os testes.

O banco de dados copiado também contém o token que conecta o plugin ao FastComments, então o site de staging executa sua própria sincronização de comentários com a mesma conta. Desative o plugin no staging quando não estiver sendo testado. Desativá-lo remove o token do banco de dados de staging e interrompe a sincronização lá. Isso não altera o site de produção.

#### Aliases de Domínio

Se o site responder em domínios adicionais configurados no Atomic na aba `Domains` do app ([Adicionando Aliases de Domínio no Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), como `www.example.com`, adicione cada alias também na página de configuração de domínios.