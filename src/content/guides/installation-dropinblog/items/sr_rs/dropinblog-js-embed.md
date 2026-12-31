Паметни исечак (Smart Snippet) ради на сајтовима који додају DropInBlog преко његовог JS уграђивања, односно `Blog Script` и `Blog Container` из `Code & Layout` у DropInBlog-у. То је препоручени метод, јер DropInBlog поставља секцију за коментаре директно након садржаја чланка.

Сајт који користи JS уграђивање може уместо тога да дода FastComments код на своју страницу, поред DropInBlog кода. Користите ово када секција за коментаре треба да буде постављена ван блога контејнера, на пример у делу распореда странице који DropInBlog не приказује. Не користите оба метода, јер ће се секција за коментаре додати два пута.

DropInBlog приказује листу чланака и сваки чланак на истој страници, а отвара чланак тако што дода `?p=` и слаџ чланка у адресу. Следећи код учитава секцију за коментаре само када адреса садржи `?p=`, тако да листа чланака и странице категорија не приказују ниједну. Ако блог користи DropInBlog SEO Supercharger за чисте URL адресе чланака, адресе не садрже `?p=`, па уместо тога користите Паметни исечак.

Налепите код у HTML странице блога, директно након `Blog Container`:

[inline-code-attrs-start title = 'DropInBlog JS уграђивање са FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

Прва линија је `Blog Container` који се већ налази на страници. Оставите `Blog Script` из DropInBlog-а тамо где јесте.

Овим методом секција за коментаре појављује се испод свега што DropInBlog приказује за чланак, укључујући линк `Back to Blog` и сродне чланке. Да бисте је приказали директно након садржаја чланка, користите Паметни исечак.