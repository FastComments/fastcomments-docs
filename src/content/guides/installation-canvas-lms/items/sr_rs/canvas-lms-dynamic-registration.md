FastComments такође подржава LTI 1.3 Dynamic Registration у Canvas-у. Уместо да ручно креирате Developer Key и копирате Client ID, Canvas сам региструје FastComments за вас, а регистрациони код га повезује са вашим FastComments налогом.

#### Преузмите регистрациони код

1. Идите на <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">своју FastComments LTI 1.3 страницу за конфигурацију</a>.
2. Оставите **Platform** на **Auto-detect** и кликните **Generate URL**.
3. Задржите URL који се појави. Код је последњи део тог URL-а. Истиче 30 минута након генерисања и важи само једном.

#### Региструјте FastComments у Canvas-у

1. Пријавите се у Canvas као администратор и идите на **Admin** > ваш налог > **Apps** > **Manage**.
2. Кликните **Install a New App**, изаберите **Dynamic Registration** и унесите овај **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas отвара FastComments екран који тражи регистрациони код. Налепите URL из претходног корака (или само код на његовом крају) и кликните **Connect**.
4. Прегледајте апликацију у Canvas-у и завршите инсталацију. FastComments захтева поставке **Assignment View**, **Rich Content Editor** и **Link Selection** (ставка модула) и ниво приватности **Public**, тако да се имена, имејлови и аватари користе за пријављивање студената и наставника.

Нова конфигурација се појављује на <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">вашој FastComments Canvas LTI страници</a>, а покретања раде на исти начин као код конфигурације направљене помоћу Developer Key-а. Наставите са [Add to a Course](#canvas-lms-add-to-course).

Ако екран са кодом каже да код није пронађен, он је истекао или је већ искоришћен. Генеришите нови URL и покушајте поново.