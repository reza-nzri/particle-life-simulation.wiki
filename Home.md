Welcome to the particle-life-simulation wiki!

**Wie wir arbeiten:**

**Anforderung**: Alle können Tickets nachvollziehen mit so wenig Fragen wie möglich

**Tickets erstellen:**

* Jedes Ticket ist ein Ziel aus dem PDF Dokument je nach Milestone
* Falls notwendig können Untertickets erstellt werden aber IMMER mit Referenz auf das Ursprungsticket
* Anforderungen müssen mit der Seitenzahl aus der PDF referenziert werden
* Abschlussticket pro Milestone


**Ticket beenden:**

Änderungen etc. als Kommentar ins Ticket schreiben und in review schieben und sich selber entfernen

**Ticket review:**

man kann sich selber ein Ticket zum reviewn nehmen und dann das Ticket bzw. Pull Request reviewn und anschließend nach Done schieben (+ sich selber als Reviewer im Pull request eintragen) -> Pull Request reviewn und Ticekt reviewn immer zusammen

**Ablauf der Ticketbearbeitung**
1. Implementierung
1. Person A nimmt sich ein Ticket, weist es sich zu und verschiebt es in In Progress.
2. Person A implementiert die Anforderungen.
3. Person A erstellt einen Pull Request (PR) und verschiebt das Ticket in Review.
2. Review
4. Person B nimmt sich ein Ticket aus Review, weist es sich zu und trägt sich als Reviewer im Pull Request ein.
5. Person B überprüft die Implementierung.
   - Änderungen erforderlich: Person A überarbeitet die Implementierung. Anschließend erfolgt ein erneutes Review.
   - Keine Änderungen erforderlich: Person B genehmigt den Pull Request.
3. Abschluss
6. Person A mergt den genehmigten Pull Request.
7. Das Ticket wird in Done verschoben.

**Sonderfall**: Mehrere Pull Requests pro Ticket
- Jeder Pull Request muss einzeln reviewed und genehmigt werden.
- Das Ticket bleibt in Review, bis alle Pull Requests genehmigt und gemergt wurden.
- Erst anschließend wird das Ticket in Done verschoben.

