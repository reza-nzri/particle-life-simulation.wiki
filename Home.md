# Welcome to the particle-life-simulation wiki!

## Wie wir arbeiten

**Anforderung**: Alle können Tickets nachvollziehen mit so wenig Fragen wie möglich

### Tickets erstellen

- Jedes Ticket ist ein Ziel aus dem PDF Dokument je nach Milestone
- Falls notwendig können Untertickets erstellt werden aber IMMER mit Referenz auf das Ursprungsticket
- Anforderungen müssen mit der Seitenzahl aus der PDF referenziert werden
- Abschlussticket pro Milestone

### Ticket beenden

Änderungen etc. als Kommentar ins Ticket schreiben und in review schieben und sich selber entfernen

### Ticket review

man kann sich selber ein Ticket zum reviewn nehmen und dann das Ticket bzw. Pull Request reviewn und anschließend nach Done schieben (+ sich selber als Reviewer im Pull request eintragen) -> Pull Request reviewn und Ticekt reviewn immer zusammen

---

## Ablauf der Ticketbearbeitung

### 1. Implementierung

- Person A nimmt sich ein Ticket, weist es sich zu und verschiebt es in `In progress`.
- Person A implementiert die Anforderungen.
- Person A erstellt einen Pull Request (PR), sofern erforderlich, weist das Ticket den vorgesehenen Reviewern zu und verschiebt es in `To review`.

### 2. Review

- Mindestens eine Person B nimmt sich das Ticket aus `To review`, verschiebt es in `In review`, entfernt die übrigen Assignees, weist es sich selbst zu und trägt sich gegebenenfalls als Reviewer im Pull Request ein.
- Weitere Reviewer können sich bei Bedarf selbst dem Ticket zuweisen.
- Person B überprüft die Implementierung bzw. die Ergebnisse des Tickets.
  - **Änderungen erforderlich:** Person A überarbeitet die Implementierung. Anschließend erfolgt ein erneutes Review.
  - **Keine Änderungen erforderlich:** Person B genehmigt gegebenenfalls den Pull Request und dokumentiert das Review-Ergebnis als Kommentar im Ticket.

### 3. Abschluss

- Person A mergt nach erfolgreichem Review und erfolgreicher CI den genehmigten Pull Request, sofern vorhanden.
- Person A verschiebt das Ticket in `Done`.

### Sonderfall: Mehrere Pull Requests pro Ticket

- Jeder Pull Request muss einzeln reviewed und genehmigt werden.
- Das Ticket bleibt in `In review`, bis alle Pull Requests genehmigt und gemergt wurden.
- Erst anschließend wird das Ticket in `Done` verschoben.

> **Für das Review eines bestehenden Tickets wird kein separates Review-Ticket erstellt.**