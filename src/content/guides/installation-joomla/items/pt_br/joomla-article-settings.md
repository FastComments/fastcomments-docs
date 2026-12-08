O plugin adiciona uma aba **FastComments** ao editor de artigos no administrador e no front end.

<div class="screenshot white-bg">
    <div class="title">Aba FastComments no Editor de Artigos</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="Aba FastComments no Editor de Artigos" />
</div>

| Configuração | Descrição |
|---|---|
| **Comentários** | **Usar configurações do plugin** aplica as regras de categoria do plugin. **Mostrar** e **Ocultar** as sobrepõem para este artigo. |
| **Identificador de Thread** | Vazio usa `joomla-article-<id>`. Defina um valor para usar uma thread diferente. |

Um Identificador de Thread personalizado tem dois usos:

- **Manter uma thread importada.** Se os comentários foram importados de outro sistema sob um identificador diferente, como a URL antiga do artigo, insira esse identificador para exibir os comentários importados no artigo.
- **Compartilhar uma thread entre artigos.** Artigos com o mesmo identificador exibem os mesmos comentários. Quando um deles é excluído, a sincronização de páginas mantém a thread compartilhada no lugar.