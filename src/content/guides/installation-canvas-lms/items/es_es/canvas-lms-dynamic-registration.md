FastComments también es compatible con el Registro Dinámico LTI 1.3 en Canvas. En lugar de crear una Developer Key y copiar un Client ID a mano, Canvas registra FastComments por ti, y un código de registro lo vincula a tu cuenta de FastComments.

#### Obtener un Código de Registro

1. Ve a <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">tu página de Configuración LTI 1.3 de FastComments</a>.
2. Deja **Platform** en **Auto-detect** y haz clic en **Generate URL**.
3. Guarda la URL que aparece. El código es la última parte de la misma. Caduca 30 minutos después de generarlo y solo funciona una vez.

#### Registrar FastComments en Canvas

1. Inicia sesión en Canvas como administrador y ve a **Admin** > tu cuenta > **Apps** > **Manage**.
2. Haz clic en **Install a New App**, elige **Dynamic Registration** e introduce esta **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas abre una pantalla de FastComments que pide un código de registro. Pega la URL del paso anterior (o solo el código al final de la misma) y haz clic en **Connect**.
4. Revisa la aplicación en Canvas y finaliza la instalación. FastComments solicita las ubicaciones **Assignment View**, **Rich Content Editor** y **Link Selection** (elemento de módulo) y el nivel de privacidad **Public**, por lo que los nombres, correos electrónicos y avatares se utilizan para iniciar la sesión de estudiantes e instructores.

La nueva configuración aparece en <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">tu página de Canvas LTI de FastComments</a>, y los lanzamientos funcionan de la misma manera que una configuración creada con una Developer Key. Continúa con [Add to a Course](#canvas-lms-add-to-course).

Si la pantalla del código indica que el código no se encontró, es que ha caducado o ya se ha utilizado. Genera una nueva URL e inténtalo de nuevo.