FastComments Joomla-udvidelsen tilføjer realtidskommentarer, live chat, collab chat og billedchat til Joomla-artikler. Den fungerer med Joomla 4.4, 5 og 6. For Joomla 3-sider, inklusive kommentarer på K2-elementer, se [Joomla 3 og K2](#joomla-3-and-k2).

Udvidelsen er en enkelt pakke, der installerer:

- **Content - FastComments**, et plugin, der tilføjer kommentar-widgeten til artikler og kommentartællinger til artikellister
- **FastComments - Widget**, et modul, der placerer kommentarer, live chat, collab chat eller billedchat på enhver side
- **FastComments - Recent Comments**-, **Recent Discussions**- og **Top Pages**-modulerne
- et delt bibliotek, som pluginet og modulerne bruger

<div class="screenshot white-bg">
    <div class="title">Kommentarer under en Joomla-artikel</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Kommentarer under en Joomla-artikel" />
</div>

## Installér pakken

1. Download `pkg_fastcomments-<version>.zip` fra den [seneste udgivelse](https://github.com/FastComments/fastcomments-joomla/releases/latest). Brug pakkens ZIP-fil, ikke "Source code"-arkiverne, som ikke kan installeres.
2. I Joomla-administrationen skal du gå til `System > Install > Extensions`.
3. Under fanen `Upload Package File` skal du trække ZIP-filen ind.

Installationsprogrammet tjekker Joomla- og PHP-versionerne, installerer alle dele af pakken og aktiverer pluginet. Bekræftelsesbeskeden linker til pluginets indstillinger.

## Opdateringer

Pakken registrerer FastComments-opdateringsserveren. Nye versioner vises under `System > Update > Extensions` og installeres som enhver anden Joomla-opdatering. Indstillingerne bevares på tværs af opdateringer.

<sup>Bemærk!</sup> Udvidelsen afhænger kun af Joomla-kernen. Der er ingen andre udvidelser eller biblioteker at installere.