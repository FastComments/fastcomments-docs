FastComments также поддерживает LTI 1.3 Dynamic Registration в Canvas. Вместо того чтобы создавать ключ разработчика и вручную копировать Client ID, Canvas регистрирует FastComments за вас, а регистрационный код связывает его с вашим аккаунтом FastComments.

#### Получите регистрационный код

1. Перейдите на <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">страницу конфигурации LTI 1.3 вашего аккаунта FastComments</a>.
2. Оставьте **Platform** в значении **Auto-detect** и нажмите **Generate URL**.
3. Сохраните появившийся URL. Код — это последняя его часть. Он истекает через 30 минут после генерации и работает один раз.

#### Зарегистрируйте FastComments в Canvas

1. Войдите в Canvas как администратор и перейдите в **Admin** > ваш аккаунт > **Apps** > **Manage**.
2. Нажмите **Install a New App**, выберите **Dynamic Registration** и введите этот **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas откроет экран FastComments с запросом регистрационного кода. Вставьте URL из предыдущего шага (или только код в его конце) и нажмите **Connect**.
4. Проверьте приложение в Canvas и завершите установку. FastComments запрашивает размещения **Assignment View**, **Rich Content Editor** и **Link Selection** (элемент модуля), а также уровень приватности **Public**, поэтому имена, адреса электронной почты и аватары используются для входа студентов и преподавателей.

Новая конфигурация появится на <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">странице Canvas LTI вашего аккаунта FastComments</a>, и запуски будут работать так же, как при конфигурации, созданной с помощью ключа разработчика. Продолжите с раздела [Добавление в курс](#canvas-lms-add-to-course).

Если на экране ввода кода сообщается, что код не найден, значит он истек или уже был использован. Сгенерируйте новый URL и попробуйте снова.