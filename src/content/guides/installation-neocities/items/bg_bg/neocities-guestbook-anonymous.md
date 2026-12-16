По подразбиране уиджетът иска от посетителя имейл адрес преди първия коментар. За гостуна книга (guestbook) това може да се изключи, така че посетителите да подписват само с име.

1. Отворете [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) и създайте правило за персонализиране.
2. Въведете `guestbook` в полето `URL ID`. Така правилото се прилага само за уиджета, чийто `urlId` е `guestbook`. Оставете полето празно, за да се прилага правилото към всяка страница.
3. Под `Anonymization` активирайте `Allow Anonymous Comments`. Полето за имейл става незадължително.
4. За да премахнете полето за имейл, активирайте също `Hide Email Inputs`.
5. Запазете правилото.

Тези настройки се съхраняват в акаунта на FastComments и не са част от кода на страницата.

Свързани настройки са описани в [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon), [Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs) и [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label).