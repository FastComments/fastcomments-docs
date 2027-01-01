#### Atualização

O plugin é atualizado substituindo seu diretório no repositório. Em um novo branch:

[inline-code-attrs-start title = 'Atualizar o plugin FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Envie o branch e abra pull requests como na primeira instalação. O plugin detecta a nova versão na primeira requisição do WordPress após o deploy e atualiza suas tabelas do banco de dados, se necessário. A conexão com o FastComments e as configurações do plugin são mantidas.

O painel `Plugins` do VIP Dashboard lista as atualizações disponíveis para os plugins implantados ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Remoção

Desativar o plugin remove o token de conexão do banco de dados do WordPress e cancela o agendamento do evento de sincronização. Este código é executado apenas quando o plugin é desativado na tela `Plugins`. Remover a linha de `plugin-loader.php` não o executa, e o token e o evento agendado permanecem no banco de dados.

Para remover um plugin que foi ativado via código:

1. Remova a linha `wpcom_vip_load_plugin()` de `/client-mu-plugins/plugin-loader.php` e faça o deploy. Mantenha o diretório `plugins/fastcomments`.
2. Na tela `Plugins`, clique em `Activate` abaixo do FastComments se o plugin estiver inativo e, em seguida, clique em `Deactivate`.
3. Exclua o diretório `plugins/fastcomments` do repositório e faça o deploy.

Os comentários que foram sincronizados com o WordPress permanecem no banco de dados do WordPress, e a seção de comentários do tema é exibida novamente. Os comentários na sua conta FastComments não são excluídos. Para copiar os comentários recentes para o WordPress antes, execute `Manually Sync` antes de remover o plugin.