---
name: youtrack-start-ticket
description: Setzt ein YouTrack-Ticket auf "In Progress" und hinterlegt einen internen Kommentar mit dem Link zur Claude-Session. Verwenden, sobald mit der Umsetzung eines YouTrack-Tickets begonnen wird, vor der ersten Dateiänderung (im Plan-Modus nach der Freigabe des Plans). Nicht verwenden, wenn ein Ticket nur gelesen, analysiert, besprochen oder angelegt wird.
---

# Behavior

Im Ticket soll sichtbar sein, dass Claude daran arbeitet, und die zugehörige Session soll sich von dort aus öffnen lassen.

Dieser Skill gilt als Zustimmung des Benutzers zu genau zwei Änderungen: Status auf "In Progress" setzen und den internen Kommentar anlegen. Alles andere am Ticket bleibt unverändert. Auf "Fixed" wird das Ticket wie bisher über den Commit gesetzt (Skill `commit-messages`).

Nur die Hauptsession führt den Ablauf aus, Subagents nicht. Werden mehrere Tickets umgesetzt, gilt er für jedes Ticket, sobald dessen Umsetzung beginnt.

## Ablauf

1. **Ticket bestimmen.** Die Ticket-Id (`<ProjectPrefix>-<Nummer>`) stammt vom Benutzer oder eindeutig aus dem Kontext und darf nicht geraten werden. Sind mehrere YouTrack-Connectoren verbunden, denjenigen verwenden, in dem das Projekt existiert. Gibt es das Projekt in mehreren, nachfragen.

2. **Status prüfen.** Mit `get_issue` den aktuellen Status und mit `get_issue_fields_schema` den genauen Namen von Feld und Wert ermitteln (z. B. `State`: `In Progress` oder `Status`: `In Bearbeitung`).
   - Bereits in Bearbeitung: Status nicht ändern, weiter mit Schritt 4.
   - Bereits abgeschlossen (z. B. `Fixed`, `Verified`, `Won't fix`, `Duplicate`, `Obsolete`): den Benutzer fragen, ob das Ticket wieder geöffnet werden soll.
   - Kein passender Wert vorhanden: den Benutzer fragen statt einen Wert zu erfinden.

3. **Status setzen** mit `update_issue`, z. B. `customFields: { "State": "In Progress" }`.

4. **Session ermitteln.**
   - Claude-Desktop-App: `mcp__ccd_session_mgmt__get_session` mit `session_id: "self"` aufrufen und `link` und `sessionId` aus dem Ergebnis übernehmen. Den Link nicht selbst zusammensetzen, das Format kann sich ändern.
   - Tool nicht vorhanden oder kein `link` im Ergebnis: Variante ohne Link verwenden (siehe unten).

5. **Doppelten Kommentar vermeiden.** Mit `get_issue_comments` alle Seiten der Kommentare lesen. Enthält einer bereits die Id dieser Session, keinen weiteren anlegen. Eine andere Session am selben Ticket bekommt einen eigenen Kommentar.

6. **Internen Kommentar anlegen** mit `add_issue_comment`. Der Kommentar muss immer eingeschränkt sichtbar sein, da Kunden Tickets mitlesen können:
   - `permittedGroups` mit dem Team des Projekts, ermittelt über `find_user_groups` (z. B. `<Projektname> Team`).
   - Ist das Team nicht eindeutig, stattdessen `permittedUsers` mit dem Login aus `get_current_user`.
   - Ist keine Einschränkung möglich, keinen Kommentar anlegen und den Benutzer informieren.

7. **Melden**, in einer Zeile, was gesetzt wurde. Schlägt ein Schritt fehl, das ebenfalls melden und mit der Umsetzung fortfahren.

## Kommentar

Nur diesen Text verwenden, keine Inhalte aus der Session ergänzen.

Mit Link:

```md
In Bearbeitung mit Claude: [Session öffnen](<link>)

Session-ID: `<sessionId>`
```

Ohne Link:

```md
In Bearbeitung mit Claude: `claude --resume ${CLAUDE_SESSION_ID}`
```

Link und Befehl funktionieren nur auf dem Rechner, auf dem die Session liegt.
