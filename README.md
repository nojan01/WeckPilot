# WeckPilot

**Deutsch** | [English](README.en.md)

WeckPilot ist eine moderne, native Wecker-Anwendung für macOS. Mehrere
Weckzeiten, Wochenpläne und eine sanft ansteigende Lautstärke lassen sich in
einer kompakten Oberfläche verwalten.

## Funktionen

- beliebig viele einmalige oder wiederkehrende Alarme
- individuelle Wochentage und Beschriftungen
- Snooze-Funktion und progressiv ansteigende Lautstärke
- lokale Speicherung der Einstellungen
- deutsche und englische Oberfläche mit automatischer Systemspracherkennung
  und manueller Sprachwahl
- optionaler Wake-Helper, der den Mac für einen Alarm aufwecken kann
- native, signierte und von Apple notarisierte macOS-App

## Download

Die aktuelle signierte Version steht unter
[Releases](https://github.com/nojan01/WeckPilot/releases/latest) als DMG bereit.

Voraussetzung ist ein Mac mit Apple Silicon. Für den optionalen Wake-Helper
werden Administratorrechte und die Xcode Command Line Tools benötigt, weil der
mitgelieferte Swift-Quelltext lokal kompiliert und als LaunchDaemon installiert
wird.

## Entwicklung

Benötigt werden Node.js, Rust und die Tauri-Voraussetzungen für macOS.

```bash
npm ci
npm run tauri:dev
```

Einen Release-Build erstellt:

```bash
npm run tauri:build
```

Der vollständige signierte und notarisierte Release-Prozess verwendet die im
macOS-Schlüsselbund hinterlegte Developer-ID und das Notarisierungsprofil
`DesktopProfileManager`:

```bash
./release-macos.sh
```

Die Web-Oberfläche liegt in `dist/`, der native Tauri-Code in `src-tauri/`.

## Themen-Schnittstelle

Desktop-Themen wie [Winter Theme](https://github.com/nojan01/Winter_Theme_macOS)
können den nächsten Alarm anzeigen und WeckPilot ein- und ausblenden. Die
Schnittstelle gibt es seit Version 1.1.11. Alle Themen nutzen dieselbe
WeckPilot-App; eine eigene Variante je Thema ist nicht nötig.

**Erkennen.** `Info.plist` enthält `WeckPilotThemeControl` mit der Version der
Schnittstelle (derzeit `1`). Die Bundle-Kennung ist `com.alarmmaster.clock`.

**Starten ohne Dock-Symbol.** Ein Thema startet WeckPilot mit dem Parameter
`--desklet`. Öffnet der Benutzer die App später selbst, erscheint das
Dock-Symbol wie gewohnt.

**Steuern.** WeckPilot hört auf dem Unix-Socket `weckpilot-control.sock` im
temporären Verzeichnis des Benutzers (`$TMPDIR`). Jede Verbindung sendet genau
ein Byte:

| Byte | Wirkung |
| --- | --- |
| `s` | Fenster zeigen |
| `t` | Fenster zeigen oder, wenn es sichtbar ist, ausblenden |
| `r` | Fenster zeigen und das Dock-Symbol einblenden |

Andere Bytes werden verworfen.

**Eine Instanz.** Es läuft immer nur ein WeckPilot. Ein zweiter Start reicht
seinen Wunsch an die laufende Instanz weiter und beendet sich: mit `--desklet`
als `s`, sonst als `r`.

**Nächster Alarm.** Ist der Wake-Helper eingerichtet, steht der nächste Alarm
in `/Users/Shared/WeckPilot/schedule.json`: `enabled`, `nextWake`
(`yyyy-MM-dd'T'HH:mm:ss`, Ortszeit), `alarmTime` und `label`.

Winter Theme 0.38 nutzte die Namen `--winter-desklet`,
`winter-weckpilot.sock` und `WinterThemeDeskletLaunch`. Sie bleiben gültig.

## Datenschutz

Alarme und Einstellungen werden lokal auf dem Gerät gespeichert. Die Oberfläche
lädt die Schrift Orbitron zur Laufzeit von Google Fonts; dabei kann eine
Verbindung zu Google-Servern entstehen.

## Lizenz

Copyright © 2026 Norbert Jander

WeckPilot ist unter der [MIT-Lizenz](LICENSE) veröffentlicht. Hinweise zu den
verwendeten Open-Source-Komponenten stehen in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Die interne Bundle-ID bleibt für die Update-Kompatibilität mit bereits
installierten Versionen unverändert. Bestehende Alarme und ein vorhandener
Wake-Helper werden von WeckPilot weiterverwendet.
