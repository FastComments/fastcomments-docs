Sempre que um instrutor adiciona o FastComments através do editor do LMS ou do seletor de conteúdo (uma colocação LTI Deep Linking), o FastComments pergunta qual estilo de comentários usar. Estes são os mesmos três estilos dos nossos plugins para Moodle, Open LMS, Chamilo e Open edX.

<div class="screenshot white-bg">
    <div class="title">O Seletor de Estilo de Comentários</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="O seletor de estilo de comentários do FastComments com as opções Comments, Collab Chat e Collab Chat + Comments" />
</div>

#### Comments

Uma discussão em tópicos. Os usuários publicam comentários, respondem, votam e usam menções. **Comments** é selecionado por padrão e adiciona o mesmo tópico de comentários das versões anteriores da integração.

Inicializações que não passam pelo seletor, como uma atividade FastComments adicionada pelo seletor de atividades do Moodle, sempre usam este estilo.

#### Collab Chat

Para anotação social de uma leitura. O instrutor dá um título à leitura e cola seu texto. Títulos, listas, links, tabelas e formatação são mantidos, e imagens são mantidas quando carregam via `https`.

Os alunos abrem a leitura no LMS, destacam qualquer trecho e discutem esse trecho em um chat que abre logo ao lado. Todos no curso veem os trechos destacados e podem participar de cada discussão. Os alunos são autenticados através da inicialização LTI, assim como nos comentários.

#### Collab Chat + Comments

A mesma leitura com discussões inline, além de uma seção de comentários em tópicos abaixo dela para discussão da leitura como um todo.

#### Notas sobre Leituras

- **Cada colocação tem suas próprias discussões.** Uma leitura copiada para outro curso, ou para o curso do próximo semestre, começa com discussões novas lá. O texto da leitura é compartilhado.
- **Adicione uma nova leitura para alterações.** Os destaques são ancorados ao texto exato da leitura. Depois que os alunos começarem a discuti-la, adicione uma nova leitura para uma versão revisada.
- **O conteúdo colado é limpo.** Scripts, estilos, frames incorporados e qualquer outra coisa que não seja formatação simples de documento são removidos quando a leitura é salva. As leituras podem ter até cerca de 500 KB de texto após a limpeza.
- **As imagens carregam do host original.** Uma imagem colada em uma leitura é carregada de onde estiver hospedada, sem enviar o endereço da página do LMS, mas esse host vê o endereço IP do aluno.