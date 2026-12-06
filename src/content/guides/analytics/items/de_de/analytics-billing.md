Alle Metriken, für die Sie ratenlimitiert oder abgerechnet werden können, werden auf der [Billing Analytics Page](https://fastcomments.com/auth/my-account/analytics/billing) ausgewiesen.

Einige Beispiele für erfasste Metriken:

- Seitenaufrufe (für den aktuellen Monat)
- API Credits (für den aktuellen Monat)
- Neue gespeicherte Kommentare (für den aktuellen Monat)
- Tenant-Benutzer
- SSO-Benutzer (reguläre SSO-Benutzer ohne Admin-/Moderator-Rechte)
- SSO-Admins (SSO-Benutzer mit den Flags `isAccountOwner` oder `isAdminAdmin` - werden separat von regulären SSO-Benutzern abgerechnet)
- SSO-Moderatoren (SSO-Benutzer mit dem Flag `isCommentModeratorAdmin` - werden separat von regulären SSO-Benutzern abgerechnet)
- Moderatoren
- Domains

Für die Festpreispläne (`Mini`, `Plus` sowie die älteren Pläne `Creators` und `Pro`) dienen diese Metriken lediglich als Orientierung, um zu erkennen, ob Sie die Grenzen Ihres Kontos erreicht haben oder sich ihnen nähern.

Für den `Flex`-Plan zeigt diese Seite eine Kostenaufschlüsselung der aktuellen Nutzung für die **nächste** Rechnung. So können Sie leicht nachvollziehen, wie Sie abgerechnet werden, bevor es passiert. Frühere Rechnungen finden Sie unter [Billing History](https://fastcomments.com/auth/my-account/billing-history). Wie jede Position gezählt wird und wann die Rechnung abgerechnet wird, wird im [Billing guide](/guide-billing.html#how-flex-usage-is-measured) erklärt.

Die Metriken `Page Loads`, `API Credits` und `New Comments Stored` können bis zu eine Minute veraltet sein. Die anderen Metriken sind in Echtzeit.

Diese Informationen werden für historische Zwecke monatlich für ein Jahr gespeichert oder bis Sie Ihren Tenant löschen; die Benutzeroberfläche zeigt jedoch nur den aktuellen Zeitraum an.