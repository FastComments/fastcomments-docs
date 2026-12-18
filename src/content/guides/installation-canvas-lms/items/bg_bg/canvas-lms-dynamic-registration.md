FastComments също поддържа LTI 1.3 Dynamic Registration в Canvas. Вместо да създавате Developer Key и да копирате Client ID на ръка, Canvas регистрира FastComments за вас, а регистрационен код го свързва с вашия FastComments акаунт.

#### Получаване на регистрационен код

1. Отидете на <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">вашата страница за LTI 1.3 конфигурация в FastComments</a>.
2. Оставете **Platform** на **Auto-detect** и кликнете **Generate URL**.
3. Запазете URL адреса, който се появява. Кодът е последната част от него. Изтича 30 минути след генерирането и работи само веднъж.

#### Регистриране на FastComments в Canvas

1. Влезте в Canvas като администратор и отидете на **Admin** > вашия акаунт > **Apps** > **Manage**.
2. Кликнете **Install a New App**, изберете **Dynamic Registration** и въведете този **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas отваря екран на FastComments, който иска регистрационен код. Поставете URL адреса от предишната стъпка (или само кода в края му) и кликнете **Connect**.
4. Прегледайте приложението в Canvas и завършете инсталацията. FastComments изисква разположенията **Assignment View**, **Rich Content Editor** и **Link Selection** (module item) и нивото на поверителност **Public**, така че имена, имейли и аватари се използват за влизане на студенти и преподаватели.

Новата конфигурация се появява на <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">вашата FastComments Canvas LTI страница</a>, а стартирането работи по същия начин като конфигурация, направена с Developer Key. Продължете с [Добавяне към курс](#canvas-lms-add-to-course).

Ако екранът за кода съобщи, че кодът не е намерен, той е изтекъл или вече е използван. Генерирайте нов URL и опитайте отново.