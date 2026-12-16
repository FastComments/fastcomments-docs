Neocities sendet mit jeder Seite einen `Content-Security-Policy`-Header. Dieser Header beschränkt, welche externen Ressourcen eine Seite laden und kontaktieren darf.

Bis zum 31. Oktober 2026 blockierte die Richtlinie für kostenlose Konten, dass Skripte Daten von anderen Websites anfordern, und blockierte Formulare beim Absenden an andere Websites. Kommentar-Widgets, die von beidem abhängig waren, funktionierten auf kostenlosen Konten nicht.

Seit diesem Datum verwenden kostenlose Konte eine gelockerte Richtlinie:

[inline-code-attrs-start title = 'Neocities Content-Security-Policy für kostenlose Konten'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

Der FastComments-Code lädt ein Skript von `cdn.fastcomments.com` und rendert den Kommentarbereich in einem iframe, der von `fastcomments.com` bereitgestellt wird. Diese Richtlinie erlaubt beides. Weder ein Supporter-Tarif noch eine Änderung der Website sind erforderlich.

Falls der Kommentarbereich nicht angezeigt wird, öffnen Sie die Browser-Entwicklerkonsole auf der Seite und prüfen Sie auf Meldungen, die `Content-Security-Policy` erwähnen.