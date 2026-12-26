Alle Metriken, für die Sie ratenlimitiert oder abgerechnet werden können, werden auf der [Billing Analytics Page](https://fastcomments.com/auth/my-account/analytics/billing) berichtet.

Einige Beispielmetriken, die erfasst werden:

- Seitenaufrufe (für den aktuellen Monat)
- API Credits (für den aktuellen Monat)
- Neue gespeicherte Kommentare (für den aktuellen Monat)
- Tenant-Benutzer
- SSO-Benutzer (reguläre SSO-Benutzer ohne Admin-/Moderator-Rechte)
- SSO-Admins (SSO-Benutzer mit den Flags `isAccountOwner` oder `isAdminAdmin` - werden separat von regulären SSO-Benutzern abgerechnet)
- SSO-Moderatoren (SSO-Benutzer mit dem Flag `isCommentModeratorAdmin` - werden separat von regulären SSO-Benutzern abgerechnet)
- Moderatoren
- Domains

Für die Festpreistarife (`Creators` und `Pro`, sowie `Mini`, `Plus` und `Business` für Konten, die diese haben), dienen diese Metriken lediglich als Orientierung, um zu wissen, ob Sie nahe an den Grenzen Ihres Kontos sind oder diese erreicht haben. Der `Unlimited`-Tarif hat keine Grenzen, daher zeigt er dort nur Ihre Nutzung an.

Für den `Flex`-Tarif zeigt diese Seite eine Kostenaufschlüsselung der aktuellen Nutzung für die **nächste** Rechnung. So können Sie leicht nachvollziehen, wie Sie abgerechnet werden, bevor es passiert. Frühere Rechnungen finden Sie unter [Billing History](https://fastcomments.com/auth/my-account/billing-history). Wie jede Position gezählt wird und wann die Rechnung belastet wird, wird im [Billing guide](/guide-billing.html#how-flex-usage-is-measured) erklärt.

Die Metriken `Page Loads`, `API Credits` und `New Comments Stored` können bis zu einer Minute veraltet sein. Die anderen Metriken sind in Echtzeit.

Diese Informationen werden monatlich für ein Jahr gespeichert – oder bis Sie Ihren Tenant löschen – zu historischen Zwecken, aber die Benutzeroberfläche zeigt nur den aktuellen Zeitraum an.