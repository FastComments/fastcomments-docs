Snippet düzenleyici açılır. İçerik alanının üzerinde `Code View` seçeneğini seçin, ardından aşağıdaki kodu içerik alanına yapıştırın:

[inline-code-attrs-start title = 'DropInBlog FastComments Akıllı Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

FastComments'a giriş yaptığınızda, snippet `demo` yerine kiracı kimliğinizi (tenant ID) içerir. Hâlâ `tenantId: 'demo'` gösteriyorsa, giriş yapın ve bu sayfayı yeniden yükleyin veya `demo` yerine kiracı kimliğinizi yazın.

Sağdaki `Snippet Name` alanına `FastComments` gibi bir ad girin. Bu ad yalnızca DropInBlog içinde gösterilir. `Active` seçeneğini açık bırakın.

<div class="screenshot white-bg">
    <div class="title">Snippet Düzenleyicide FastComments Kodu</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="DropInBlog Akıllı Snippet düzenleyicisinin Code View bölümüne yapıştırılmış FastComments kodu" />
</div>

Snippet kaydedildiğinde, düzenleyici kodu yeniden biçimlendirir ve `<div>` içine bir `<br>` ekler. Bu, yorum bölümünü etkilemez.