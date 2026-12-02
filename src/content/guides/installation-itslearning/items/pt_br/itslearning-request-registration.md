Uma ferramenta LTI 1.3 que ainda não está na biblioteca de aplicativos do itslearning precisa ser registrada pelo itslearning. A documentação para desenvolvedores do itslearning descreve dois caminhos:

- Registro na biblioteca de aplicativos. O itslearning adiciona uma ferramenta à sua biblioteca global de aplicativos quando um cliente em comum solicita. A solicitação passa pelo escritório local do itslearning.
- Registro apenas para o site. A capacidade de registrar seu próprio aplicativo apenas para o seu site pode ser habilitada pelo suporte local do itslearning.

Entre em contato com seu contato de suporte do itslearning, solicite um desses caminhos para o FastComments e forneça os valores abaixo.

#### Configuração da Ferramenta FastComments

O itslearning solicita ao provedor da ferramenta estes valores:

| Campo do itslearning | Valor do FastComments |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Nível de Privacidade

O nível de privacidade do itslearning para uma ferramenta tem como padrão Anonymous. Solicite um nível de privacidade que envie o nome e o e-mail do usuário. O FastComments usa o nome como o nome de exibição do comentarista e o e-mail para notificações. Quando nenhum nome é enviado, os comentaristas são exibidos como "LMS User".

#### Deployment ID

O itslearning pode gerar um Deployment ID para cada site de cliente ou usar um Deployment ID global para a ferramenta. Solicite um Deployment ID para o seu site.

#### Valores Retornados pelo itslearning

Após o registro, o itslearning fornece:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Guarde esses valores para a próxima etapa.