O WordPress VIP recomenda ativar plugins via código. Um plugin que não é ativado via código pode ser ativado na tela `Plugins` do admin do WordPress.

#### Ativar via Código

Adicione a seguinte linha ao `/client-mu-plugins/plugin-loader.php` e faça commit no mesmo branch do plugin:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

O caminho para o arquivo principal é obrigatório. `wpcom_vip_load_plugin( 'fastcomments' )` procura por `fastcomments/fastcomments.php` ou `fastcomments/plugin.php`, e o plugin não possui nenhum desses arquivos.

Após o deployment, a tela `Plugins` mostra o FastComments como habilitado via código, sem os links `Activate` e `Deactivate`.

Os hooks de ativação não são executados para plugins ativados via código ([Ativar um plugin via código](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). O plugin FastComments não depende do seu hook de ativação. Ele cria suas tabelas no banco de dados e agenda seu evento de sincronização na primeira requisição do WordPress após ser carregado, portanto não precisa ser ativado primeiro na tela `Plugins`.

#### Ativar na Tela Plugins

Sem a linha no `plugin-loader.php`, vá para `Plugins` no admin do WordPress de cada ambiente e clique em `Activate` abaixo do FastComments. Essa ativação é armazenada no banco de dados do ambiente, portanto uma sincronização de dados de outro ambiente a sobrescreve.

#### Multisite

Um plugin carregado com `wpcom_vip_load_plugin()` fica ativo em todos os sites de uma rede multisite. Cada site é conectado ao FastComments separadamente, e um site não entra em contato com o FastComments até que um administrador abra a configuração do FastComments nele. Sites que não estão conectados mantêm o sistema de comentários do WordPress.

Para carregar o plugin apenas em sites selecionados, verifique o ID do site:

[inline-code-attrs-start title = 'Carregar o Plugin em Sites Selecionados da Rede'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]