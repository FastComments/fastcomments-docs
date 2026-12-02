Скриптови се учитавају када се Hexo покрене. Ако је `hexo server` већ покренут, зауставите га и покрените поново како би учитао `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Покретање локалног сервера'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Отворите пост на `http://localhost:4000/` да проверите да ли се виџет за коментаре појављује испод садржаја поста.

Када се виџет појави како се очекује, генеришите и деплојујте сајт својим уобичајеним поступком, на пример:

[inline-code-attrs-start title = 'Генерисање и деплој'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` уклања фајл кеша и претходно генерисане фајлове, тако да се сви постови поново генеришу са новим скриптом.