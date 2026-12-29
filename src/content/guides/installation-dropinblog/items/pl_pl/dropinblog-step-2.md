Otwiera się edytor snippetu. Nad obszarem treści wybierz `Code View`, a następnie wklej poniższy kod do obszaru treści:

[inline-code-attrs-start title = 'DropInBlog FastComments Smart Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Po zalogowaniu do FastComments snippet zawiera Twój identyfikator najemcy (tenant ID) zamiast `demo`. Jeśli nadal wyświetla się `tenantId: 'demo'`, zaloguj się i odśwież tę stronę lub zastąp `demo` swoim identyfikatorem najemcy.

W polu `Snippet Name` po prawej stronie wpisz nazwę, np. `FastComments`. Nazwa jest wyświetlana tylko w DropInBlog. Pozostaw przełącznik `Active` włączony.

<div class="screenshot white-bg">
    <div class="title">Kod FastComments w edytorze snippetu</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="Kod FastComments wklejony do widoku Code View edytora DropInBlog Smart Snippet" />
</div>

Po zapisaniu snippetu edytor przeformatowuje kod i dodaje `<br>` wewnątrz `<div>`. Nie wpływa to na sekcję komentarzy.