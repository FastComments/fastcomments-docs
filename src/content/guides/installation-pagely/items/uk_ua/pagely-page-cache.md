PressCACHE — це кеш сторінок на основі NGINX від Pagely. Віджет FastComments рендериться в браузері відвідувача: кешований HTML містить елемент `<div id="fastcomments-widget">` та скрипт, що завантажується з `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` для EU-акаунтів). Для відвідувачів, які не авторизовані в WordPress, конфігурація віджета на сторінці ідентифікує лише публікацію, тому одна й та сама кешована сторінка може обслуговувати їх усіх. Нові коментарі з'являються без очищення кешу.

#### Очищення кешу після активації

Сторінки, кешовані до активації плагіна, все ще містять попередню секцію коментарів теми. PressCACHE [автоматично очищає відповідні сторінки](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) під час зміни або публікації публікації, але активація плагіна не змінює жодну публікацію. Після завершення налаштування FastComments один раз очистіть усі кешовані сторінки, використовуючи один із методів з [інструкцій з очищення](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site) Pagely:

- Адмін-панель WordPress: натисніть `Pagely`, потім `App Dashboard`, і натисніть `Purge All Caches + CDN`.
- Панель керування Atomic: натисніть `Apps` у лівому меню, виберіть застосунок, натисніть іконку CDN під назвою застосунку, і натисніть `Purge Cache`. Дата `Last Purged` оновлюється до поточного часу.
- WP-CLI через SSH, з домашнього каталогу сайту ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Очищення кешу сторінок та CDN Pagely'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Авторизовані користувачі та SSO

Коли опція SSO плагіна увімкнена, кожна сторінка містить SSO-пейлоад для користувача WordPress, який авторизований. PressCACHE не обслуговує кешовані сторінки відвідувачам, авторизованим у WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), тому сторінка, що містить SSO-пейлоад одного користувача, не обслуговується іншому відвідувачу.

Pagely може налаштувати [кастомні ключі кешу](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), включно з ключем, який обслуговує кешовані сторінки авторизованим користувачам. Не використовуйте правило, що кешує сторінки для авторизованих користувачів, коли SSO FastComments увімкнено.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) доставляє статичні ресурси сайту, такі як CSS, JavaScript, зображення та шрифти. Скрипт FastComments та API-запити віджета надсилаються на сервери FastComments, а не на домен сайту, тому PressCDN їх не кешує.