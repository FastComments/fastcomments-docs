O FastComments também suporta Registro Dinâmico LTI 1.3 no Canvas. Em vez de criar uma Developer Key e copiar um Client ID manualmente, o Canvas registra o FastComments para você, e um código de registro o vincula à sua conta FastComments.

#### Obter um Código de Registro

1. Acesse <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">sua página de Configuração LTI 1.3 do FastComments</a>.
2. Deixe **Platform** em **Auto-detect** e clique em **Generate URL**.
3. Guarde a URL que aparece. O código é a última parte dela. Ele expira 30 minutos após ser gerado e funciona apenas uma vez.

#### Registrar o FastComments no Canvas

1. Faça login no Canvas como administrador e vá para **Admin** > sua conta > **Apps** > **Manage**.
2. Clique em **Install a New App**, escolha **Dynamic Registration** e insira esta **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. O Canvas abrirá uma tela do FastComments solicitando um código de registro. Cole a URL da etapa anterior (ou apenas o código no final dela) e clique em **Connect**.
4. Revise o aplicativo no Canvas e conclua a instalação. O FastComments solicita as posições **Assignment View**, **Rich Content Editor** e **Link Selection** (item de módulo) e o nível de privacidade **Public**, de modo que nomes, e-mails e avatares são usados para autenticar alunos e instrutores.

A nova configuração aparece em <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">sua página Canvas LTI do FastComments</a>, e os lançamentos funcionam da mesma forma que uma configuração feita com uma Developer Key. Continue com [Adicionar a um Curso](#canvas-lms-add-to-course).

Se a tela de código informar que o código não foi encontrado, ele expirou ou já foi usado. Gere uma nova URL e tente novamente.