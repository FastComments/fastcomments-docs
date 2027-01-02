O widget de comentários só carrega uma extensão quando o script dela vem de um local que sua conta permite. Caso contrário, a extensão é ignorada e o
resto do widget carrega normalmente.

Uma extensão é carregada quando seu `path` é um dos seguintes:

- Em um domínio configurado para sua conta, na página <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">Meus Domínios</a>.
- Um script que você adicionou aos seus scripts permitidos.
- Em um domínio que você adicionou aos seus domínios permitidos, ou em um subdomínio dele.
- Em `localhost`, para desenvolvimento.

#### Permitindo Scripts e Domínios

Se você hospeda suas extensões em outro lugar que não seja seu próprio site, por exemplo em uma CDN, adicione esse local na
página <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Fontes de Extensão</a>. Esta página não está no
menu do painel. Você também pode encontrá-la digitando `extension` na caixa de pesquisa no topo do painel. Você precisa ser um administrador da conta
para abri-la.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Página Fontes de Extensão com uma lista de scripts permitidos e uma lista de domínios permitidos, cada uma com um campo para adicionar outro'; title='Fontes de Extensão' app-screenshot-end]

Existem duas listas:

- **Scripts Permitidos** permite um script pelo seu endereço `https` completo, como `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  A query string é ignorada, então você ainda pode adicionar algo como `?v=2` ao `path` para contornar caches.
- **Domínios Permitidos** permite todos os scripts em um domínio e seus subdomínios, como `static.example.com`.

Cada lista pode ter até 100 entradas. Elas não são cobradas como domínios, e o widget de comentários não pode ser usado nelas, a menos que também estejam
configuradas em Meus Domínios.

As alterações podem levar até um minuto para ter efeito.

#### CDNs Públicas

As extensões podem ler e alterar tudo no widget de comentários, então permita apenas locais nos quais você confia.

CDNs públicas e hosts de arquivos como `cdn.jsdelivr.net`, `unpkg.com` e `raw.githubusercontent.com` não podem ser adicionados como um domínio, porque qualquer pessoa
pode publicar um script lá. Em vez disso, adicione o endereço do seu script em Scripts Permitidos, e inclua uma versão nele se a CDN suportar isso.

#### Usando a API

Ambas as listas fazem parte do objeto `Tenant`, como `allowedExtensionScripts` e `allowedExtensionDomains`. Você pode defini-las
ao <a href="/guide-api.html#tenant-post">criar</a> ou <a href="/guide-api.html#tenant-patch">atualizar</a> um tenant.

#### Minha Extensão Não Carrega

Verifique se:

- O `path` começa com `https://`.
- O domínio no `path` está configurado para sua conta, ou o script ou seu domínio está listado na página Fontes de Extensão.
- O `tenantId` na configuração do widget é a conta à qual você o adicionou.
- O endereço em Scripts Permitidos tem o mesmo caminho do que você usa, incluindo letras maiúsculas e minúsculas.