У кореном фасцикли вашег пројекта (фасцикла која садржи `mkdocs.yml`), направите следеће фасцикле и празне фајлове:

[inline-code-attrs-start title = 'Локације фајлова'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

Додајте следећа подешавања у `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Спојите ова подешавања са онима која се већ налазе у фајлу. Ако је `custom_dir` већ подешен, користите постојећу фасциклу уместо `overrides`.

- `site_url` је адреса на којој је сајт објављен. MkDocs је користи за генерисање пуног URL-а сваке странице, што FastComments користи за линкове у и-мејловима са обавештењима и на страници за модерацију. Инстант учитавање (`navigation.instant`) такође захтева ово подешавање.
- `custom_dir` је фасцикла која садржи прилагођавања шаблона. Фајлови у њој замењују фајлове теме са истом путањом.
- Путање у `extra_javascript` су релативне у односу на фасциклу `docs`.