Pluginet tilføjer et **FastComments**-faneblad til artikelredigeringen i administratoren og på forsiden.

<div class="screenshot white-bg">
    <div class="title">FastComments-faneblad i artikelredigeringen</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="FastComments-faneblad i artikelredigeringen" />
</div>

| Indstilling | Beskrivelse |
|---|---|
| **Comments** | **Use plugin settings** anvender pluginets kategoriregler. **Show** og **Hide** tilsidesætter dem for denne artikel. |
| **Thread Identifier** | Tom bruger `joomla-article-<id>`. Angiv en værdi for at bruge en anden tråd. |

En brugerdefineret Thread Identifier har to anvendelsesområder:

- **Bevare en importeret tråd.** Hvis kommentarer blev importeret fra et andet system under et andet identifikator, f.eks. artikelens gamle URL, skal du indtaste den identifikator for at vise de importerede kommentarer på artiklen.
- **Dele en tråd mellem artikler.** Artikler med samme identifikator viser de samme kommentarer. Når en af dem slettes, efterlader side-synkroniseringen den delte tråd urørt.