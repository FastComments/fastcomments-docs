itslearning é certificado pela 1EdTech como uma plataforma LTI Advantage Complete. A certificação cobre LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0 e Assignment and Grade Services 2.0. Veja a [listagem de certificação 1EdTech para itslearning](https://site.imsglobal.org/certifications?query=itslearning).

A itslearning não documenta o LTI Dynamic Registration, portanto a URL de registro gerada na <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">página de Configuração LTI 1.3</a> do FastComments não é usada para a itslearning. A conexão é configurada manualmente por meio da troca de valores de configuração:

1. Você solicita o registro ao suporte da itslearning e fornece os endpoints do FastComments.
2. A itslearning retorna um Client ID, um Deployment ID e os endpoints da plataforma.
3. O suporte do FastComments registra esses valores na sua conta FastComments.
4. Um administrador do sistema adiciona o aplicativo FastComments em **Administration** > **Manage apps**.
5. Os professores adicionam o FastComments aos planos de curso.

Cada item do FastComments em um curso tem seu próprio tópico de comentários, identificado pelo LTI resource link ID.