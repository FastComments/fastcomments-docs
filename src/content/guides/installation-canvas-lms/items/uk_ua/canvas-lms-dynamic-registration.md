FastComments також підтримує LTI 1.3 Dynamic Registration у Canvas. Замість того, щоб створювати Developer Key і вручну копіювати Client ID, Canvas сам реєструє FastComments, а реєстраційний код пов'язує його з вашим обліковим записом FastComments.

#### Отримайте реєстраційний код

1. Перейдіть на <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">сторінку налаштування LTI 1.3 у FastComments</a>.
2. Залиште **Platform** як **Auto-detect** і натисніть **Generate URL**.
3. Збережіть URL, який з'явиться. Код — це остання його частина. Він діє 30 хвилин після генерації та працює лише один раз.

#### Зареєструйте FastComments у Canvas

1. Увійдіть у Canvas як адміністратор і перейдіть до **Admin** > ваш обліковий запис > **Apps** > **Manage**.
2. Натисніть **Install a New App**, оберіть **Dynamic Registration** і введіть цей **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas відкриє екран FastComments із запитом реєстраційного коду. Вставте URL з попереднього кроку (або лише код у його кінці) і натисніть **Connect**.
4. Перегляньте застосунок у Canvas та завершіть встановлення. FastComments запитує розміщення **Assignment View**, **Rich Content Editor** і **Link Selection** (елемент модуля), а також рівень приватності **Public**, тому імена, електронні пошти та аватари використовуються для входу студентів і викладачів.

Нова конфігурація з'явиться на <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">сторінці Canvas LTI у FastComments</a>, а запуски працюватимуть так само, як і з конфігурацією, створеною за допомогою Developer Key. Продовжте з розділу [Додавання до курсу](#canvas-lms-add-to-course).

Якщо на екрані коду повідомляється, що код не знайдено, він закінчився або вже був використаний. Згенеруйте новий URL і спробуйте ще раз.