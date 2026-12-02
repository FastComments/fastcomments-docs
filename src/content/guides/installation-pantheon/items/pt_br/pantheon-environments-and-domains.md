#### Domínios de Plataforma

Cada ambiente do Pantheon é servido em um domínio de plataforma:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

O FastComments só carrega em domínios listados na [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains) da sua conta. Adicione o domínio personalizado do site Live e cada domínio de plataforma no qual você visualiza o site com o FastComments habilitado.

#### Código e Conteúdo Entre Ambientes

O código sobe de Dev para Test para Live por meio de deploys. O conteúdo desce: cada ambiente tem seu próprio banco de dados e arquivos, e Test e Dev podem ser atualizados com uma cópia do banco de dados do Live. Portanto, o plugin ou módulo do FastComments precisa ser ativado ou habilitado em cada ambiente, e suas configurações são armazenadas por ambiente.

Quando Test ou Dev recebe uma cópia do banco de dados do Live, a cópia inclui as configurações do FastComments salvas no Live.

#### Tópicos de Comentários em Dev e Test

O tópico de comentários de uma página é identificado pelo ID do conteúdo, não pelo domínio. O plugin do WordPress usa o ID do post, e o módulo do Drupal usa `drupal-<entity type>-<entity ID>`, a menos que o campo defina um identificador personalizado. Quando Dev ou Test tem uma cópia do banco de dados do Live e usa a mesma conta do FastComments, um post em Dev ou Test exibe o mesmo tópico de comentários que no Live, e os comentários postados lá aparecem no Live. Exclua os comentários de teste no painel de moderação do FastComments.

No WordPress, o banco de dados copiado também contém o token que conecta o plugin ao FastComments, então o site Dev ou Test executa sua própria sincronização de comentários com a mesma conta. Desative o plugin em Dev e Test quando não estiver sendo testado. Desativá-lo remove o token do banco de dados desse ambiente e interrompe a sincronização ali. Isso não altera o Live.

#### Ambientes em Repouso

O Pantheon Cron não é executado em ambientes ociosos que foram desativados. No WordPress, a sincronização do plugin não é executada em um ambiente enquanto ele estiver desativado. O widget não depende do cron.