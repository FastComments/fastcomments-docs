Estas etapas se aplicam a apps Softr Classic.

Um bloco Item Details exibe todos os registros na mesma página. O registro é selecionado pela URL, por exemplo `https://yourapp.softr.app/item-details?recordId=XXXXX`. Um único bloco Custom Code nessa página atende a todos os registros, e o código usa o ID do registro para identificar o tópico de comentários.

1. Abra a página que contém o bloco Item Details no Softr Studio.
2. Adicione um bloco abaixo do bloco Item Details e selecione `Static`, depois `Custom code`.
3. Abra as configurações do bloco e cole o seguinte código:

[inline-code-attrs-start title = 'Código FastComments para Item Details do Softr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // URLs de SEO do Softr terminam em /r/ seguido do ID do registro.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Sem um registro, não há tópico para exibir.
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

Substitua `demo` pelo seu tenant ID, que é exibido na [página de código da conta](https://fastcomments.com/auth/my-account/get-acct-code).

Publique o app e abra dois registros a partir da sua lista. Cada registro tem seu próprio tópico de comentários.

#### URLs de Registro

O Softr documenta duas formas de URL para um registro: o parâmetro de consulta `recordId` e a forma de SEO `https://yourdomain.com/page-name/SEO-slug/r/recordID`. O código lê o ID do registro de qualquer uma das formas.

Se a URL não contiver um ID de registro, o código não renderiza o widget.

#### Usando Várias Páginas Item Details

O tópico é identificado pelo ID do registro e não pela página. Se duas páginas Item Details exibirem o mesmo registro, ambas mostrarão os mesmos comentários. Para manter os tópicos separados, altere o prefixo `softr-record-` em uma das páginas. Veja [URL ID](/guide-customizations-and-configuration.html#url-id) para detalhes.