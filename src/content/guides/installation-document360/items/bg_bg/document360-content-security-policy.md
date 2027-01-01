Document360 има опционална настройка Content Security Policy (CSP), която ограничава кои външни ресурси може да зарежда сайтът на базата знания. Ако е активирана, добавете домейните на FastComments към политиката. Ако не е активирана, не се изисква промяна.

1. В портала на базата знания отидете на `Settings` > `Knowledge base site` > `Security`.
2. Добавете `https://cdn.fastcomments.com` в полето `Script source`.
3. Добавете `https://fastcomments.com` в полето `Frame source`.
4. Кликнете `Save`.

Разделяйте няколко домейна в едно поле със запетаи.

За FastComments акаунти в региона на ЕС използвайте `https://cdn-eu.fastcomments.com` и `https://eu.fastcomments.com` вместо това.

Ако уиджетът не се появи, отворете конзолата за разработчици в браузъра на страница със статия и проверете за съобщения, които споменават `Content-Security-Policy`.