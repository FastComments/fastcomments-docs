Pametni izrezek deluje na spletnih straneh, ki dodajo DropInBlog z njegovo vdelavo JS, torej `Blog Script` in `Blog Container` iz `Code & Layout` v DropInBlog. To je priporočena metoda, ker DropInBlog postavi odsek za komentarje neposredno za vsebino objave.

Spletna stran, ki uporablja vdelavo JS, lahko namesto tega doda kodo FastComments na svojo stran, poleg kode DropInBlog. To uporabite, kadar naj bo odsek za komentarje postavljen zunaj vsebnika bloga, na primer v delu postavitve strani, ki ga DropInBlog ne izriše. Ne uporabljajte obeh metod hkrati, sicer se odsek za komentarje doda dvakrat.

DropInBlog prikazuje seznam objav in vsako objavo na isti strani, objavo pa odpre tako, da naslovu doda `?p=` in slug objave. Naslednja koda naloži odsek za komentarje le, kadar naslov vsebuje `?p=`, tako da seznam objav in strani kategorij ne prikažejo odseka. Če blog uporablja DropInBlogov SEO Supercharger za čiste URL-je objav, naslovi ne vsebujejo `?p=`, zato namesto tega uporabite Pametni izrezek.

Kodo prilepite v HTML strani bloga, neposredno za `Blog Container`:

[inline-code-attrs-start title = 'DropInBlog JS vdelava s FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Prva vrstica je `Blog Container`, ki je že na strani. `Blog Script` iz DropInBlog pustite, kjer je.

S to metodo se odsek za komentarje prikaže pod vsem, kar DropInBlog izriše za objavo, vključno s povezavo `Back to Blog` in sorodnimi objavami. Če ga želite prikazati neposredno za vsebino objave, uporabite Pametni izrezek.