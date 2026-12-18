## YouTrack-Ticket referenz

Wenn der Commit zu einem bekannten YouTrack-Ticket gehört, wird nach einer Leerzeile eine Referenzzeile ergänzt:

```
#<ProjectPrefix>-<Ticketnummer> fixed <Version>
```

Bei mehreren Tickets:

```
(#<ProjectPrefix>-<Nummer1>, #<ProjectPrefix>-<Nummer2>) fixed version <Version>
```

In YouTrack prüfen ob das Feld `Behoben in Build` die aktuelle Kalenderwoche im Format `YY.WW` als auswählbare Option enthält. Wenn nicht, soll der Benutzer darauf hingewiesen werden, dass er das Feld in YouTrack anlegen soll. Danach wird `build <YY.WW>` **am Ende derselben Referenzzeile** angehängt, getrennt durch ein Leerzeichen:

```
#<ProjectPrefix>-<Ticketnummer> fixed <Version> build <YY.WW>
```

bzw. bei mehreren Tickets:

```
(#<ProjectPrefix>-<Nummer1>, #<ProjectPrefix>-<Nummer2>) fixed version <Version> build <YY.WW>
```

Wichtig: `build <YY.WW>` darf **nie in einer eigenen Zeile** und nie nach einer Leerzeile stehen. YouTrack wertet die Referenzzeile als einen einzigen Befehl aus; steht `build` in einer anderen Zeile, wird `Behoben in Build` nicht gesetzt.

Richtig:

```
#AP-766 fixed 11.0.1 build 26.50
```

Falsch:

```
#AP-766 fixed 11.0.1

build 26.50
```

Wenn keine Auswahloptionen bestehen, so wird `build <YY.WW>` weggelassen.

## Allgemeine Informationen

- Die Ticketnummer (`<ProjectPrefix>-<Ticketnummer>`) stammt aus YouTrack.
- `<Version>` ist die aktuelle Version aus `version.json` im Repo-Root.
- Diese Zeile **nur ergänzen, wenn eine konkrete Ticketnummer bekannt ist** (z. B. vom User genannt oder aus dem Kontext ersichtlich). Ohne bekannte Ticketnummer wird die Zeile weggelassen — sie wird nicht erfunden oder geraten.

## git-Zweige

Wenn der Commit auf einen separaten Zweig passieren soll, so soll der Zweig den Namen `<typ>/<ticket-id>` haben, wobei Typ den Wert `hotfix` oder `feature` hat. 
Bei mehreren Varianten des tickets, benenne die Zweige in folgendem Format z.B. `<typ>/<ticket-id>/<variante-benennung>`.