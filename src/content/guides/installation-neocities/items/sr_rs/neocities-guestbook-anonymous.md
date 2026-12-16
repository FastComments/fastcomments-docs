Подразумевано, виџет тражи од посетиоца адресу е-поште пре првог коментара. За књигу гостију ово може бити искључено како би посетиоци потписивали само именом.

1. Отворите [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) и направите правило прилагођавања.
2. Унесите `guestbook` у поље `URL ID`. Правило се тада примењује само на виџет чији је `urlId` `guestbook`. Оставите поље празно да би се правило примењивало на сваку страницу.
3. Под `Anonymization`, омогућите `Allow Anonymous Comments`. Поље за е-пошту постаје опционо.
4. Да бисте уклонили поље за е-пошту, омогућите и `Hide Email Inputs`.
5. Сачувајте правило.

Ова подешавања се чувају у FastComments налогу и нису део кода на страници.

Сродна подешавања су описана у [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon), [Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs) и [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label).