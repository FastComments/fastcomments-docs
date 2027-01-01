Deze handleiding voegt de FastComments live commenting widget toe aan een documentatiesite gebouwd met MkDocs.

MkDocs bevat geen commentaarsysteem. De widget wordt toegevoegd via de instelling `theme.custom_dir`, die individuele themasjablonen overschrijft vanuit een map in je project. Het geïnstalleerde thema wordt niet bewerkt.

De instructies zijn afhankelijk van het thema dat is ingesteld in `mkdocs.yml`:

- Voor Material for MkDocs (`name: material`), begin met [Stap 1: Configureer de Overrides-map](#mkdocs-material-step-1).
- Voor de thema's die bij MkDocs worden meegeleverd (`name: mkdocs` en `name: readthedocs`), zie [Opmerkingen toevoegen aan de mkdocs- en readthedocs-thema's](#mkdocs-built-in-themes).

De beheerders van Material for MkDocs hebben aangekondigd dat het thema op 5 mei 2027 het einde van zijn levensduur bereikt ([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs)). De stappen in deze handleiding gelden voor versie 9.

Deze handleiding vereist een FastComments-account. [Je kunt hier een account aanmaken.](https://fastcomments.com/auth/tenant-signup?packageId=flex)