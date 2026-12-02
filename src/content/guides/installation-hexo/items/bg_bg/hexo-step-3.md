Скриптовете се зареждат, когато Hexo стартира. Ако `hexo server` вече работи, спрете го и го стартирайте отново, така че да зареди `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Стартиране на локалния сървър'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Отворете публикация на `http://localhost:4000/`, за да проверите дали уиджетът за коментари се появява под съдържанието на публикацията.

Когато уиджетът се появи както се очаква, генерирайте и разгърнете сайта с обичайния си работен процес, например:

[inline-code-attrs-start title = 'Генериране и разгръщане'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` премахва кеш файла и предишно генерираните файлове, така че всички публикации се регенерират с новия скрипт.