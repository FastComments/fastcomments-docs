As seções de canal e estrutura fornecem URLs para suas entradas através da configuração `Entry URI Format`. Quando o Craft corresponde uma requisição a uma entrada, ele renderiza o `Template` designado da seção e fornece a esse template uma variável `entry`.

1. No painel de controle, vá para `Settings` → `Sections`.
2. Clique na seção cujas entradas devem ter comentários, por exemplo, um canal de blog.
3. Anote o caminho na configuração `Template` da seção. O arquivo do template está localizado na pasta `templates/` do projeto.

Adicionar o widget a este template limita os comentários às entradas dessa seção. Para adicionar comentários às entradas em várias seções, repita a próxima etapa no template de cada seção, ou adicione o widget a um layout compartilhado conforme descrito em [Adding the Widget to a Shared Layout](#craft-cms-shared-layout).