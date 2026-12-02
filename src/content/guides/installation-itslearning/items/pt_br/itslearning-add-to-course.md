Os apps do itslearning estendem o menu **Add** de um curso, e recursos criados com um app podem ser adicionados a um plano.

#### Adicionar FastComments a um Plano

1. Abra o curso e clique no título do plano. Se o plano não estiver na página inicial do curso, encontre-o na aba **Plans**.
2. Na seção **Resources and activities**, clique em **Add**.
3. Clique em **Show all** para listar todos os tipos de recursos disponíveis para você.
4. Selecione **FastComments**.
5. Na configuração **Visibility** do plano e nas configurações do recurso, ative **Visible for students**.

Recursos adicionados pela aba **Resources** do curso, em vez de um plano, não são adicionados a um plano.

#### Identidade do Tópico

Cada recurso do FastComments tem seu próprio tópico de comentários, identificado pelo LTI resource link ID.
#### Restringir Acesso Público (Recomendado)

Por padrão, os dados de comentários do FastComments são publicamente legíveis. Qualquer pessoa que consiga adivinhar a URL de um tópico ou seu endpoint de API pode visualizar seus comentários, mesmo fora do itslearning. Para discussões de curso, restrinja a visualização aos usuários que iniciam o FastComments a partir do itslearning.

Abra sua <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">página de personalização do widget</a> e crie uma regra com **Require SSO To View Comments** ativado, depois defina o nível de segurança como **Secure SSO** para que os tópicos só possam ser carregados através do launch LTI assinado.

Consulte [Protegendo Tópicos de Comentários Com Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) para o passo a passo completo, incluindo como limitar a regra a um único domínio ou página.