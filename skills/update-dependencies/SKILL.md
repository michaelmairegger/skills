---
name: update-dependencies
description: Beschreibt, wie NuGet- und npm-Pakete aktualisiert werden und wie dabei `version.json` mitzuführen sind. Verwenden, wann immer NuGet-Pakete, npm-Pakete oder die Projekt-/.NET-Versionsnummer aktualisiert werden sollen
---

# Pakete aktualisieren

- Es dürfen keine GIT Änderungen ausständig sein.
- Wenn ein Major-Versionssprung eines Paketes durchgeführt wird, lese [Breaking Changes](references/breaking-changes.md)

# Major Updates von `Angular` `.NET`

- Aktualisierungen sollen auf eigenen Branches (`migrate/<Typ>/<Major>`) durchgeführt werden, welche abschließend in den aktuellen Branch gemerged werden.
- Sind bei beiden Technologien Updates notwending werden diese mit einen Oktobus-merge gemerged.

## Allgemeine Hinweise

- Rate nicht die neue Versionsnummer: Sie muss der tatsächlich installierten oder veröffentlichten .NET-SDK-Patch-Version entsprechen (z. B. überprüft über `dotnet --version` oder die offizielle .NET-Release-Ankündigung unter `https://dotnet.microsoft.com/en-us/download/dotnet`).
- Verwende diesen Skill bei Änderungen des .NET Patchversion (z. B. `10.0.10` → `10.0.11`). Für größere Migrationsschritte auf neue Major-Versionen (z.B. `.NET 10` → `.NET 11`) verwende vorab den skill `migrate-dotnet{OLD_VERSION}-to-dotnet{NEW_VERSION}` (z.B. `migrate-dotnet10-to-dotnet11` für die Migration von .NET 10 zu .NET 11) welcher im Plugin `dotnet-upgrade@dotnet-agent-skills` verfügbar ist
- Wenn keine .NET-Patchversion verfügbar ist so sollen keine Pakete aktualisiert werden, es sei denn, einer der folgenden Fälle tritt ein:
  - Die neue .NET Version wurde noch nicht in den Hauptbranch (z.b. `main`, `master`) gemerget.
  - Nach Rückfrage, wenn bejaht wurde, dass die Pakete trotzdem aktualisiert werden sollen.
- Beim Update der Major-Version von Syncfusion Paketen muss ein neuer Lizenzschlüssel angefordert werden. Minor-Versionen können mit dem bestehenden Lizenzschlüssel genutzt werden, daher können diese ohne Lizenzänderung aktualisiert werden.
- Nach jedem Update von Syncfusion-Paketen müssen die Lokalisierungsdateien mit dem Skill `update-syncfusion-l10n` abgeglichen werden.
- Alle Pakete mit demselben Prefix (z. B. `syncfusion`, `sentry`) (NuGet und NPM) müssen, um Kompatibilitätsprobleme zu vermeiden, auf die gleiche Hauptversion aktualisiert werden. Wenn dies nicht möglich ist, muss der Benutzer um Bestätigung gebeten werden, dass die Aktualisierung für diese Pakete trotzdem durchgeführt werden soll.

## Paketaktualisierungen

| Paketmanager | Dateiendung | Updateüberprüfung | Weiterführende Schritte |
|-------|---|---|---|
| NuGet | `*.slnx`, `*.sln`, `*.csproj` | `dotnet list package --outdated` | [Updateschritte](references/update.nuget.md) |
| NuGet | `*.esproj` | Überprüfe, ob ein neues Sdk, welches im Projekt Knoten mit dem Sdk Attribut angegeben ist, verfügbar ist | Version aktualisieren |
| NPM   | `package.json` | `npm outdated`| [Updateschritte](references/update.npm.md) |
| PUB   | `pubspec.yaml` | `dart pub outdated`| [Updateschritte](references/update.pub.dev.md) |

## Commit-Konventionen für Paket-Updates

- Es gilt grundsätzlich der `commit-messages`-Skill
- Commit-Konvention (etablierte Ausnahme vom sonstigen `type:`-Format): `chore: bump version to <Version>`

## Empfohlene Reihenfolge

1. Verfügbare .NET-Patchversion prüfen → `version.json`. Prüfen, ob das SDK in den gehosteten Images der Build-Pipelines vorinstalliert ist, Workaround ggf. hinzufügen oder entfernen, siehe [.NET-SDK in den Build-Pipelines](references/update.nuget.md#net-sdk-in-den-build-pipelines)
2. Übrige NuGet-Paketversionen in `src/Directory.Packages.props` aktualisieren, mit `dotnet build` verifizieren.
3. `esproj` SDK-Version prüfen und ggf. aktualisieren, mit `dotnet build` verifizieren.
3. npm-Pakete aktualisieren (`npm update` bzw. `ng update` für Angular-Kernpakete), mit `npm run build` verifizieren.
4. Abschließenden Commit erstellen
5. Falls `release/vX.0`-Branches existieren: nach Rückfrage den Hauptbranch in jeden Release-Branch mergen, siehe [Release-Branches](references/update.nuget.md#release-branches-bei-mehreren-net-versionen)
