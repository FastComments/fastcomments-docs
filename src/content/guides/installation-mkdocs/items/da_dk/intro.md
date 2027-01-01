Denne guide tilføjer FastComments live-kommentar-widget til en dokumentationsside bygget med MkDocs.

MkDocs inkluderer ikke et kommentarsystem. Widgetten tilføjes med indstillingen `theme.custom_dir`, som overskriver individuelle temaskabeloner fra en mappe i dit projekt. Det installerede tema redigeres ikke.

Instruktionerne afhænger af det tema, der er sat i `mkdocs.yml`:

- For Material for MkDocs (`name: material`), start med [Trin 1: Konfigurer Overrides-mappen](#mkdocs-material-step-1).
- For de temaer, der følger med MkDocs (`name: mkdocs` og `name: readthedocs`), se [Tilføj kommentarer til mkdocs- og readthedocs-temaerne](#mkdocs-built-in-themes).

Vedligeholderne af Material for MkDocs har annonceret, at temaet udgår den 5. maj 2027 ([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Trinene i denne guide gælder for version 9.

Denne guide kræver en FastComments-konto. [Du kan oprette en konto her.](https://fastcomments.com/auth/tenant-signup?packageId=flex)