1. На портале базы знаний перейдите в `Settings` > `Knowledge base site`.
2. В левой панели навигации откройте `Site customization` и нажмите `Custom CSS & JavaScript`.
3. Выберите вкладку `JavaScript`.
4. Вставьте следующий код. Если в редакторе уже есть код, вставьте его после существующего кода.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Код языка по умолчанию для вашей базы знаний.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Верните false, чтобы скрыть комментарии в статье.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Элемент d360-article-content есть только на страницах статей.
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. Замените `demo` на ваш ID арендатора (tenant ID), который показан в [фрагменте кода в вашем аккаунте FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
6. Если язык по умолчанию вашей базы знаний — не английский, замените `en` на его код языка.
7. Нажмите `Save`.

Вкладка `JavaScript` принимает только JavaScript. Не добавляйте теги `<script>` вокруг кода.

Если ваш аккаунт FastComments находится в регионе ЕС, загружайте скрипт с `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавьте `region: 'eu'` в объект, передаваемый в `window.FastCommentsUI`.

Код работает следующим образом:

- Скрипт FastComments загружается один раз. Document360 генерирует событие `articleload` каждый раз при обновлении содержимого статьи, и `render` выполняется при каждом событии.
- Когда читатель открывает другую статью, предыдущий виджет удаляется с помощью `destroy()`, и для новой статьи создаётся новый виджет.
- Виджет размещается в конце основной области контента, под статьёй, блоком обратной связи и похожими статьями.
- На главной странице нет статьи, поэтому виджет там не отображается.

ID элемента `main-content` и имя элемента `d360-article-content` взяты из разметки сайтов Document360 и не описаны в документации Document360. Если виджет перестанет появляться после обновления Document360, проверьте, что оба элемента по-прежнему существуют на странице статьи.