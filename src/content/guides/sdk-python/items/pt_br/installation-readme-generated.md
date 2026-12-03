### Instalar a partir do GitHub

Instale diretamente a partir de uma tag de release (recomendado, totalmente reproduzível):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

Fixe a tag em vez de um branch para que os builds sejam determinísticos. A mesma forma funciona no `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

Cada [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) marcado também possui um wheel compilado anexado, caso você prefira instalar um artefato binário diretamente.

### Conteúdo da Biblioteca

Esta biblioteca contém dois módulos: o cliente de API gerado e a biblioteca principal em Python, que contém utilitários escritos à mão para facilitar o trabalho com a API, incluindo suporte a SSO.

- [Documentação da Biblioteca Cliente de API](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Documentação da Biblioteca Principal, Incluindo Exemplos de SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### APIs Públicas vs Protegidas

Para o cliente de API, existem três classes: `DefaultApi`, `PublicApi` e `ModerationApi`. A `DefaultApi` contém métodos que exigem sua chave de API, e a `PublicApi` contém métodos que podem ser chamados diretamente de um navegador/dispositivo móvel/etc sem autenticação. A `ModerationApi` fornece um conjunto extenso de APIs de moderação ao vivo e rápidas. Todo método da `ModerationApi` aceita um parâmetro `sso` e pode autenticar via SSO ou um cookie de sessão do FastComments.com.