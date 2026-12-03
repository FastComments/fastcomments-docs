Agentkosten sind **tokenbasiert**. Jeder LLM-Aufruf gibt eine Tokenanzahl zurück, die Plattform rechnet diese anhand des Preises pro Token des Modells in USD-Cents um, und die Cents werden gegen die Budgets des Agents und des Tenants abgerechnet.

### Was abgerechnet wird

- **Alle LLM-Aufrufe**, einschließlich des Aufrufs, der keine Tool-Aktionen erzeugt („der Agent hat entschieden, nichts zu tun"). Inferenz wird auch dann bezahlt, wenn keine Aktion resultiert.
- **Dry-Run-Aufrufe**. Dry-Run bedeutet „nicht handeln, aber den LLM trotzdem aufrufen" - der LLM-Aufruf kostet dasselbe. Siehe [Dry-Run-Modus](#dry-run-mode).
- **Replay-Aufrufe**. Replays sind Dry-Run-Läufe gegen historische Kommentare. Sie kosten Tokens. Siehe [Testläufe (Replays)](#test-runs-replays).

### Was nicht abgerechnet wird

- **Trigger, die nie einen LLM-Aufruf erzeugen.** Fälle, die vor dem LLM verworfen werden (Budget überschritten, Rate-Limit, Scope-Mismatch, Abrechnung ungültig, Loop-Prävention), kosten null Tokens. Siehe [Verwerfungsgründe](#drop-reasons).
- **Tool-Dispatch.** Der Aufruf von `pin_comment` oder eines anderen Tools kostet selbst keine Tokens - nur der LLM-Round-Trip tut dies.
- **`search_memory`.** Es ist rein lesend und erzeugt keinen eigenen LLM-Round-Trip.

### Kosten pro Lauf

Ein einzelner Agent-Lauf kann den LLM mehrfach aufrufen - das Ergebnis jedes Tool-Aufrufs wird dem Modell zurückgespeist, damit es entweder ein weiteres Tool aufrufen oder fertig werden kann. Daher ist `tokensUsed` eines Laufs die Summe aller LLM-Round-Trips in diesem Lauf.

Die größten Faktoren für die Tokenkosten pro Lauf:

- **Lange [Start-Prompts](#personality-prompt) und [Community-Richtlinien](#community-guidelines)** - sie gehen bei jedem Lauf ein.
- **[Kontextoptionen](#context-options)** - Thread-Kontext, Nutzerhistorie, Seiten-Metadaten. Jedes davon fügt Tokens hinzu.
- **Der Kommentartext selbst** - lange Kommentare kosten mehr.
- **Mehrere Tool-Aufrufe in einem Lauf** - die Ergebnisnachricht jedes Tools wird an das Modell zurückgesendet.
- **Speicher-Lesevorgänge** - `search_memory` liefert bis zu 25 Einträge (begrenzt auf insgesamt 8000 Zeichen Inhalt). Die meisten dieser Bytes fließen in den nächsten Prompt.

**Max Tokens Per Trigger** (Standard 20.000) begrenzt die **Antwortgröße** pro LLM-Aufruf. Sie begrenzt nicht die Eingabegröße.

### Token-zu-Cents-Umrechnung

Die Plattform wendet einen einzigen Preis pro Tenant-Paket an (`flexLLMCostCents` pro `flexLLMUnit` Tokens). Der Preis pro Token ist auf Paketebene festgelegt und ändert sich daher nicht, wenn Agents auf ein [neueres Modell](#choosing-a-model) umziehen. Die [Lauf-Detailansicht](#run-detail-view) zeigt die Kosten pro Lauf in Ihrer Währung an, sobald ein Lauf abgeschlossen ist.

### Wo Kosten erfasst werden

Jeder Lauf erfasst seine rohe Tokenanzahl und die Kosten pro Lauf. Tages- und Monatssummen werden in der [Analytics-Seite](#analytics-page) zusammengefasst.

### Wie man Kosten abliest

- **Kosten pro Lauf**: [Lauf-Detailansicht](#run-detail-view) -> Feld `Cost`.
- **Tages-/Monatsaggregat**: [Analytics-Seite](#analytics-page) -> Diagramme zur Budgetnutzung und zu den Tageskosten.
- **Kosten pro Aktion**: ebenfalls in der Lauf-Detailansicht, nützlich zur Feinabstimmung, wenn die Tool-Schleife eines Agents ungewöhnlich lang ist.

### Siehe auch

- [Modellauswahl](#choosing-a-model) - auf welchem Modell Agents laufen.
- [Kontextoptionen](#context-options) - woher zusätzliche Kosten stammen.
- [Budgets-Übersicht](#budgets-overview) - harte Obergrenzen, die eskalierende Kosten verhindern.