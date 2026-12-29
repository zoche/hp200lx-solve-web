# HP 200LX – HP Solve (Web-Nachbau)

Eine eigenständige, im Browser lauffähige Web-App im Stil des legendären **HP Solve**-Gleichungslösers des HP 200LX Palmtop PC. Die Anwendung kommt ohne Backend, Build-Schritt oder Installation aus und besteht aus einer einzigen HTML-Datei (`index.html`).

> **Hinweis:** Dies ist ein inoffizieller Retro-Nachbau bzw. eine Fan-Hommage an den *HP Solve*-Gleichungslöser des HP 200LX. Das Projekt steht in keiner Verbindung zu HP Inc. und nutzt keinen originalen Firmware- oder ROM-Code. *HP* und *HP 200LX* sind Marken der jeweiligen Rechteinhaber.

> **Disclaimer:** This is an unofficial retro recreation / tribute to the *HP Solve* equation solver of the HP 200LX. It is not affiliated with, endorsed by, or sponsored by HP Inc., and contains no original firmware or ROM code. *HP* and *HP 200LX* are trademarks of their respective owners.

## Funktionen

* **Authentische HP-200LX-Optik:** Reflektierendes, grün-graues LCD-Design (umschaltbar auf Schwarz/Weiß-Kontrastmodus).
* **Softkey-Leiste (`F1`–`F8`):** Bedienbar per Maus/Touch sowie direkt über die Tastatur (`F1`–`F8`, `Enter`, `Esc`, Pfeiltasten).
* **Dynamischer Gleichungslöser:** Wert eingeben + Variablen-Softkey drücken speichert den Wert; Variablen-Softkey ohne Eingabe drücken löst die Gleichung numerisch nach dieser Variablen auf.
* **Vorinstallierte Presets:** Ohmsches Gesetz, Elektrische Leistung, Zylindervolumen, Zinseszins, Ideales Gasgesetz und Kinetische Energie.
* **`.EQN`-Import & -Export:** Kompatibel mit reinen ASCII-Textdateien und DOS-Zeilenenden (**CRLF**, `\r\n`) für den direkten Austausch mit dem echten HP 200LX.
* **Lokale Speicherung:** Eigene Gleichungen und Variablenwerte werden automatisch im `localStorage` des Browsers gesichert.

## Nutzung

### Online (GitHub Pages)
Nach dem Aktivieren von GitHub Pages ist die App direkt im Browser erreichbar unter:
`https://github.com/zoche/hp200lx-solve-web`

### Lokal / Offline
1. Repository klonen oder `index.html` herunterladen.
2. `index.html` direkt in einem modernen Browser öffnen – es wird kein Webserver benötigt.

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE).