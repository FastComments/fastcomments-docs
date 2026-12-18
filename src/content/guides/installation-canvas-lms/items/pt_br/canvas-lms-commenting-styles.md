Sempre que um instrutor adiciona o FastComments a uma Página, Quiz, Anúncio ou Módulo, o FastComments pergunta qual estilo de comentários usar. Estes são os mesmos três estilos dos nossos plugins para Moodle, Open LMS, Chamilo e Open edX.

<div class="screenshot white-bg">
    <div class="title">Escolhendo um estilo de comentários no Canvas</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="O seletor de estilo de comentários do FastComments dentro da caixa de diálogo Link Resource from External Tool do Canvas" />
</div>

#### Comments

Uma discussão encadeada. Os usuários publicam comentários, respondem, votam e usam menções. **Comments** é selecionado por padrão e adiciona o mesmo tópico de comentários das versões anteriores da integração, então instrutores que desejam apenas comentários clicam em **Add** e estão prontos.

Comentários abaixo de tarefas (o posicionamento **Assignment View**) sempre usam este estilo. Nada é perguntado ali.

#### Collab Chat

Para anotação social de uma leitura. O instrutor dá um título à leitura e cola seu texto (de um documento, uma página web ou qualquer outro lugar). Títulos, listas, links, tabelas e formatação são mantidos. Imagens são mantidas quando carregam via `https`.

Os alunos abrem a leitura no Canvas, destacam qualquer trecho e discutem esse trecho em um chat que abre logo ao lado. Todos no curso veem os trechos destacados e podem participar de cada discussão. Uma barra acima da leitura mostra quantas discussões existem e quem está online.

<div class="screenshot white-bg">
    <div class="title">Uma leitura de Collab Chat em um Módulo do Canvas</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-reading.png" alt="Uma leitura no Canvas com um trecho destacado e a barra do Collab Chat mostrando uma discussão" />
</div>

#### Collab Chat + Comments

A mesma leitura com discussões inline, além de uma seção de comentários encadeados abaixo dela para discussão da leitura como um todo.

#### Observações sobre Leituras

- **Cada posicionamento tem suas próprias discussões.** Uma leitura adicionada a dois cursos, ou copiada para o curso do próximo semestre, começa com discussões novas em cada um. O texto da leitura é compartilhado.
- **Adicione uma nova leitura para alterações.** Os destaques são ancorados ao texto exato da leitura. Depois que os alunos começarem a discuti-la, adicione uma nova leitura para uma versão revisada, em vez de esperar que as discussões antigas sejam transferidas.
- **O conteúdo colado é limpo.** Scripts, estilos, frames incorporados e qualquer outra coisa que não seja formatação simples de documento são removidos quando a leitura é salva. As leituras podem ter até cerca de 500 KB de texto após a limpeza.
- **As imagens são carregadas do host original.** Uma imagem colada em uma leitura é carregada de onde estiver hospedada, sem enviar o endereço da página do Canvas, mas esse host vê o endereço IP do aluno. Use imagens de hosts nos quais sua instituição confia.