Softr Classic-apps har en single-page application (SPA)-tilstand under `Settings`, `Advanced`. Den er slået fra som standard. Når den er slået til, skifter appen mellem sider uden at genindlæse hele siden.

I SPA-tilstand køres kode i app-niveauets header og footer kun én gang, ved den første sideindlæsning. Behold FastComments-koden i Custom Code-blokken på hver side, og flyt den ikke til app-niveauets custom code-indstillinger.

FastComments-scriptet fjerner widgetten, når dens element fjernes fra siden, så kodestykkerne i denne vejledning behøver ikke oprydningskode.