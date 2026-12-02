Скрипты загружаются при запуске Hexo. Если `hexo server` уже запущен, остановите его и запустите снова, чтобы он загрузил `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Запуск локального сервера'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Откройте пост на `http://localhost:4000/`, чтобы проверить, что виджет комментариев отображается под содержимым поста.

Когда виджет появится, как ожидается, сгенерируйте и разверните сайт вашим обычным способом, например:

[inline-code-attrs-start title = 'Генерация и развертывание'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` удаляет файл кэша и ранее сгенерированные файлы, поэтому все посты будут сгенерированы заново с новым скриптом.