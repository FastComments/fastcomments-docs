O widget HTML do Elementor aceita HTML, CSS e JavaScript, e está incluído no plugin gratuito do Elementor ([HTML widget](https://elementor.com/help/html-widget/)). Use-o para adicionar comentários a uma página individual, como uma landing page, sem o plugin do FastComments.

Por padrão, apenas administradores podem usar o widget HTML. Isso pode ser alterado no Role Manager do Elementor.

1. Abra a página no editor do Elementor.
2. Arraste o widget `HTML` do painel de widgets para a posição onde os comentários devem aparecer.
3. Cole o seguinte código no campo `HTML Code`:

[code-example-start config = {}; title = 'Código FastComments para Elementor'; code-example-end]

Publique a página, ou atualize-a se já estiver publicada.

Se você estiver logado no FastComments, o snippet acima contém seu tenant ID. Se o tenant ID no snippet for `demo`, faça login e recarregue esta página, ou substitua `demo` pelo [seu tenant ID](https://fastcomments.com/auth/my-account/get-acct-code).

#### Threads de Comentários

O snippet identifica o thread de comentários pela URL da página, então o mesmo código pode ser colado em várias páginas e cada página terá seu próprio thread. Para manter o thread quando a URL mudar, defina um [URL ID](/guide-customizations-and-configuration.html#url-id) na configuração, com um valor diferente em cada página.

#### Use Um Método por Página

O widget HTML não remove a seção de comentários do WordPress. Se a página também exibir a seção de comentários do WordPress, desative `Allow Comments` nas configurações da página.

Não adicione o snippet a posts que exibem comentários através do plugin FastComments. O plugin identifica os threads pelo ID do post do WordPress e o snippet pela URL da página, então os dois exibiriam threads diferentes. A sincronização agendada do plugin não copia comentários postados através do snippet para o banco de dados do WordPress.