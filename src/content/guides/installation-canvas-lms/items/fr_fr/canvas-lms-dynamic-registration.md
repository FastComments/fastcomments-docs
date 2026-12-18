FastComments prend également en charge l'enregistrement dynamique LTI 1.3 dans Canvas. Au lieu de créer une clé de développeur et de copier un Client ID à la main, Canvas enregistre FastComments pour vous, et un code d'enregistrement le lie à votre compte FastComments.

#### Obtenir un code d'enregistrement

1. Accédez à <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">votre page de configuration LTI 1.3 FastComments</a>.
2. Laissez **Platform** sur **Auto-detect** et cliquez sur **Generate URL**.
3. Conservez l'URL qui apparaît. Le code est la dernière partie de celle-ci. Il expire 30 minutes après sa génération et ne fonctionne qu'une seule fois.

#### Enregistrer FastComments dans Canvas

1. Connectez-vous à Canvas en tant qu'administrateur et accédez à **Admin** > votre compte > **Apps** > **Manage**.
2. Cliquez sur **Install a New App**, choisissez **Dynamic Registration**, et saisissez cette **Dynamic Registration URL** :

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas ouvre un écran FastComments demandant un code d'enregistrement. Collez l'URL de l'étape précédente (ou uniquement le code à la fin de celle-ci) et cliquez sur **Connect**.
4. Vérifiez l'application dans Canvas et terminez l'installation. FastComments demande les emplacements **Assignment View**, **Rich Content Editor** et **Link Selection** (élément de module) ainsi que le niveau de confidentialité **Public**, de sorte que les noms, e-mails et avatars soient utilisés pour connecter les étudiants et les instructeurs.

La nouvelle configuration apparaît sur <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">votre page Canvas LTI FastComments</a>, et les lancements fonctionnent de la même manière qu'une configuration créée avec une clé de développeur. Continuez avec [Ajouter à un cours](#canvas-lms-add-to-course).

Si l'écran du code indique que le code n'a pas été trouvé, il a expiré ou a déjà été utilisé. Générez une nouvelle URL et réessayez.