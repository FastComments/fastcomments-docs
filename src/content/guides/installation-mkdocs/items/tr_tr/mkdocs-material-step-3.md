Aşağıdaki kodu `docs/javascripts/fastcomments.js` dosyasına kopyalayın:

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

`demo` yerine, [FastComments hesabınızdaki kod parçacığında](https://fastcomments.com/auth/my-account/get-acct-code) gösterilen kiracı (tenant) kimliğinizi yazın.

Hesabınız AB bölgesindeyse, betik adresini `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` olarak değiştirin ve `config` nesnesine `region: 'eu'` ekleyin.

#### Anında Yükleme

`navigation.instant` özelliği etkinleştirildiğinde, Material for MkDocs sayfayı yeniden yüklemeden sayfa içeriğini değiştirir ve değiştirilen içerik içindeki betikleri yeniden çalıştırır. FastComments kodu, değiştirilen içeriğin dışında ayrı bir dosyada bulunur, böylece anında gezinme onu yeniden çalıştırmaz.

Material for MkDocs, ilk sayfa yüklemesinden sonra ve her anında gezinmeden sonra tetiklenen `document$` observable'ını sağlar. Her olayda, kod önceki sayfanın widget'ını kaldırır ve yeni sayfa için bir tane oluşturur. `embed-v2.min.js`, yorumların etkin olduğu ilk sayfada bir kez yüklenir. `document$` kullanılamıyorsa, kod sayfa yüklendiğinde çalışır.

#### Karanlık Mod

Material for MkDocs, etkin renk şemasını `<body>` öğesinin `data-md-color-scheme` özniteliğinde saklar. Kod, `hasDarkBackground` değerini bu öznitelikten alır ve bir ziyaretçi palet değiştiricisini kullandığında widget'ı günceller.

`slate`, temanın koyu renk şemasıdır. Siteniz özel bir koyu şema kullanıyorsa, `isDark` fonksiyonundaki `slate` değerini o şemanın adıyla değiştirin.