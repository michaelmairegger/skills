# NuGet-Pakete (`src/Directory.Packages.props`)

- Sollte eine `Directory.Packages.props` vorhanden und  (`ManagePackageVersionsCentrally=true`) sein, dann verwendes das Projekt Central Package Management — alle NuGet-Versionen stehen ausschließlich in `Directory.Packages.props`, nicht in den einzelnen `.csproj`-Dateien und werden auch dort aktualisiert. Ansonsten werden die Pakete in den jeweiligen `.csproj`-Dateien aktualisiert
- Ein Teil der Pakete ist an die .NET-Version gekoppelt. Diese **nicht einzeln** bearbeiten — sie werden automatisch mitgezogen, sobald sich die Version in der Datei `version.json` ändert.
- Sollte die Version in `version.json` nicht den .NET versionen entsprechen und eine andere Versionsnummer beinhalten, so passe diese Datei nicht an, dann suche in den anderen Dateien wo die .NET Version definiert wird und erhöhe sie dort
- Sollten mehrere Pakete beim `<PackageVersion>`-Eintrag eine Variable referenziert haben, so muss die entsprechende Variable auf die neue Version aktualisiert werden und nicht der einzelne Eintrag

## Überprüfung

Mit folenden Befehlen wird überprüft ob die Versionsänderungen erfolgreicht angewendet wurden
- `dotnet restore`: Pakete exisieren und werden aufgelöst
- `dotnet build`: Sollte der Befehl nicht erfolgreich ausgeführt werden so lese [Breaking Changes](breaking-changes.md)

## Tests 
- Tests sollen, sofern nicht anders angegeben, nicht ausgeführt werden.

## .NET-SDK in den Build-Pipelines

Die gehosteten Images der Build-Systeme (Azure Pipelines und GitHub Actions verwenden beide
[actions/runner-images](https://github.com/actions/runner-images)) enthalten eine neue .NET-Version oft erst einige
Tage oder Wochen nach deren Veröffentlichung.

1. Für jedes Image, das die Pipelines verwenden (z. B. `vmImage: windows-latest`, `runs-on: ubuntu-latest`), im
   jeweiligen Readme (z. B. `images/windows/Windows2025-Readme.md`, `images/ubuntu/Ubuntu2404-Readme.md`, Abschnitt
   *.NET Tools*) prüfen, ob das benötigte SDK vorinstalliert ist.
2. Wenn nicht: das SDK als Workaround in der Pipeline nachinstallieren, mit `UseDotNet@2` (Azure Pipelines) bzw.
   `actions/setup-dotnet` (GitHub Actions). Den Schritt mit einem Kommentar markieren, der angibt, wann er entfernt
   wird, mit Link auf das Image-Readme:

   ```yaml
   # Workaround: remove when https://github.com/actions/runner-images/blob/main/images/windows/Windows2025-Readme.md#net-tools contains .NET SDK 11.0.1xx
   - task: UseDotNet@2
     inputs:
       packageType: sdk
       version: '11.0.x'
   ```

   Commit-Nachricht z. B. `ci: install .NET 11 SDK until it is preinstalled in the hosted image`.
3. Bei jeder Ausführung dieses Skills nach solchen Workarounds suchen (`UseDotNet@2`, `actions/setup-dotnet`,
   Kommentar `Workaround: remove when`) und im verlinkten Readme prüfen, ob die Version inzwischen vorinstalliert ist.
   Wenn ja, den Schritt entfernen. Commit-Nachricht z. B. `ci: remove .NET 11 SDK install, preinstalled in hosted image`.

# Release-Branches bei mehreren .NET-Versionen

Gilt, wenn das Repository mehrere .NET-Versionen unterstützt und `release/vX.0`-Branches hat (z. B. `release/v11.0`).

- Der Hauptbranch (z. B. `main`) baut alle von Microsoft aktuell unterstützten .NET-Versionen, wird aber nur gebaut und getestet, nicht veröffentlicht. Seine `version.json` enthält die aktuelle .NET-Version mit Prerelease-Suffix (z. B. `11.0.1.0-alpha`).
- Änderungen werden auf dem Hauptbranch gemacht oder, falls vorhanden, auf dem Entwicklungszweig (z. B. `develop`, `dev`). Nie direkt auf einem `release/vX.0`-Branch.
- Für jede unterstützte .NET-Version gibt es einen `release/vX.0`-Branch. Er baut **nur** `netX.0` und veröffentlicht die Paketlinie `X.0.<.NET-Patch>[.<Height>]`. Er unterscheidet sich vom Hauptbranch nur in `version.json`.
- Vor dem ersten Merge prüfen, ob `version.json` in `.gitattributes` mit `merge=ours` geschützt ist. Wenn ja, muss `git config merge.ours.driver` gesetzt sein, sonst `git config merge.ours.driver true` ausführen. Ohne diese Einstellung überschreibt der Merge die `version.json` des Release-Branches.

## Neue .NET-Patchversion

1. Auf dem Hauptbranch die .NET-Version erhöhen (z. B. `src/Versions.props` und `version.json` = `11.0.1.0-alpha`). Commit-Nachricht: `chore: bump version to <Version>`.
2. Den Hauptbranch in jeden `release/vX.0`-Branch mergen. `version.json` **im Merge-Commit selbst** auf die neue netX-Version setzen (z. B. `10.0.16` auf `release/v10.0`, `11.0.1` auf `release/v11.0`). Kein eigener Commit danach, sonst passen `version.json` und .NET-Version im Merge-Commit nicht zusammen.
3. Die Merge-Nachricht ist die .NET-Version des Release-Branches (z. B. `v10.0.16` bzw. `v11.0.1`).

## Library-Fix ohne neue .NET-Version

Den Hauptbranch in jeden `release/vX.0`-Branch mergen, `version.json` bleibt unverändert. Die Version erhält die Height als 4. Stelle (z. B. `10.0.15.1`).

## Neue .NET-Major-Version

Nach der Migration des Hauptbranches (z. B. auf net12) einen neuen `release/vX.0`-Branch vom Hauptbranch erstellen und dort `version.json` auf die .NET-Version ohne Prerelease-Suffix setzen (z. B. `12.0.0`). Ältere Linien bleiben, solange ihre .NET-Version unterstützt wird, und erhalten weiterhin Merges.

## Supportende einer .NET-Version

- `netX.0` wird erst aus dem Hauptbranch entfernt, wenn Microsoft die Version nicht mehr unterstützt.
- Danach erhält `release/vX.0` keine Merges, Cherry-Picks oder Commits mehr. Jeder Push auf einen `release/v*`-Branch veröffentlicht ein neues Paket.
- Branch und Tags werden nicht gelöscht. Der letzte Tag bleibt das finale Paket.

## Tags

Prüfen, ob die Pipeline beim Build eines `release/v*`-Branches selbst Tags erstellt (z. B. ein Schritt mit `git tag` in `azure-pipelines.yml`). Wenn ja, **keinen** Tag von Hand erstellen, sonst schlägt dieser Schritt fehl. Nur wenn die Pipeline keine Tags erstellt, nach dem Merge einen Tag mit der Version erstellen (z. B. `v11.0.1`).