Aşağıdaki kodu, yorum bölümünün sayfada yer almasını istediğiniz konumdaki dosyaya yapıştırın; örneğin doğrudan kapanış `</body>` etiketinden önce:

[inline-code-attrs-start title = 'Neocities FastComments Kodu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

FastComments'a giriş yaptığınızda, kod parçacığında `demo` yerine sizin kiracı kimliğiniz (tenant ID) bulunur. Hâlâ `tenantId: 'demo'` görünüyorsa, giriş yapın ve bu sayfayı yeniden yükleyin veya `demo` yerine kiracı kimliğinizi yazın.

`<div>`, widget'ın içinde oluşturulduğu kapsayıcıdır. Yorum bölümünü sayfada başka bir yere koymak için `<div>` etiketini taşıyın ve iki `<script>` etiketini ondan sonra tutun.