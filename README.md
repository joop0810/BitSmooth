# BitSmooth

Eine schwebende Glasleiste für Windows 11 anstelle von Taskleiste, Startmenü, Alt+Tab und Schnelleinstellungen. Eine einzige Datei, in Rust
geschrieben.

**BitSmooth ist eine abgespeckte Abwandlung von [Smooth](https://github.com/fursonek/smooth) 0.5.0** von fursonek und den Mitwirkenden. Der
allergrößte Teil des Codes stammt von ihnen; ihr Verlauf ist in diesem Repository erhalten. BitSmooth ist kein offizieller Teil von Smooth.

## Was anders ist

| | Smooth 0.5.0 | BitSmooth |
|---|---|---|
| Updates | von `fursonek/smooth` | nur von `joop0810/BitSmooth` |
| Verlauf der Zwischenablage | ab Werk an | ab Werk **aus** |
| Benachrichtigungen anderer Programme | werden mitgelesen | werden nicht gelesen |
| Login-Codes erkennen | ja | entfernt |
| T3 Code, Codex, Claude Code, KI-Limits | ja | entfernt |
| Aufruf von `gh` | wenn installiert | entfernt |
| Programm und Datenordner | `smooth.exe`, `Smooth` | `bitsmooth.exe`, `BitSmooth` |

## Ausprobieren

`bitsmooth.exe` aus dem [neuesten Release](https://github.com/joop0810/BitSmooth/releases/latest) laden, dann:

```
bitsmooth.exe --try        läuft neben der Windows-Taskleiste, ändert nichts, übernimmt keine Tasten
bitsmooth.exe              ersetzt die Taskleiste
bitsmooth.exe --install    kopiert es zu den eigenen Programmen, mit Verknüpfung
bitsmooth.exe --quit       beendet es
bitsmooth.exe --restore    holt die Windows-Taskleiste zurück
bitsmooth.exe --uninstall  entfernt es
```

Die Oberfläche gibt es auf Englisch und Polnisch. Einstellungen und Daten liegen in `%LOCALAPPDATA%\BitSmooth`.

**Die Datei ist nicht signiert.** Windows kann beim ersten Start warnen, und Defender hat das Original 0.5.0 bei manchen als
`Wacatac.B!ml` gemeldet. Das kann auch hier passieren. Bitte Defender deswegen nicht abschalten; wer sichergehen will, baut selbst.

Fehlt die Taskleiste, etwa weil ein Virenscanner das Programm entfernt hat: Mit Strg+Umschalt+Esc den Task-Manager öffnen und dort den
Windows-Explorer neu starten. Blendet sie sich danach automatisch aus, lässt sich das in den Windows-Einstellungen unter Personalisierung →
Taskleiste abstellen.

## Was ins Netz geht

Ab Werk nur die Frage an GitHub, ob es eine neue Version gibt (abschaltbar unter *Settings → About*). Wetter (Open-Meteo), Kalender und
GitHub-Beiträge erst, wenn man sie einträgt. Keine Telemetrie, kein Konto.

## Selbst bauen

Benötigt [Rust](https://rustup.rs) und die Visual Studio C++ Build Tools:

```
cargo build --release --locked -p smooth-shell
```

Das Programm liegt danach in `target\release\bitsmooth.exe`. Wie ein Release entsteht, steht in [CONTRIBUTING.md](CONTRIBUTING.md), wie das
Programm aufgebaut ist, in [docs/DESIGN.md](docs/DESIGN.md).

## Lizenz

[GNU GPL, Version 3](LICENSE), wie das Original. `motion`, `shapes` und `compose` stehen unter MIT oder Apache 2.0. Wetterdaten von
[Open-Meteo](https://open-meteo.com), CC BY 4.0. Ohne Verbindung zu Microsoft.
