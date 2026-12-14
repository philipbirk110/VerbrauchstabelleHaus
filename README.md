# Zählerbuch

Verbrauchsbuch für Strom, Gas und Wasser als Web-App, nutzbar auf dem iPhone über den Home-Bildschirm.

## Dateien in diesem Repository

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App (eine Datei, keine Daten darin) |
| `apple-touch-icon.png` | Symbol für den iPhone-Home-Bildschirm |
| `README.md` | Diese Beschreibung |

**Nicht hochladen:** Sicherungsdateien, Excel-Dateien, die Start-JSON oder Fotos von Rechnungen. Das Repository ist öffentlich.

## GitHub Pages einrichten

1. Auf github.com **New repository** anlegen, zum Beispiel mit dem Namen `zaehlerbuch` und der Einstellung **Public**.
2. **Add file → Upload files**: `index.html`, `apple-touch-icon.png` und `README.md` hochladen, danach **Commit changes**.
3. **Settings → Pages**: bei Source **Deploy from a branch** wählen, Branch `main`, Ordner `/ (root)`, dann **Save**.
4. Nach ein bis zwei Minuten ist die Seite erreichbar unter `https://<benutzername>.github.io/zaehlerbuch/`.

## Auf dem iPhone

1. Adresse in **Safari** öffnen.
2. **Teilen → Zum Home-Bildschirm**.
3. In der App **Sicherung laden** wählen und die eigene Sicherungsdatei öffnen.

## Datenschutz

- Die App startet immer leer. Auf GitHub liegt nur das Programm.
- Die Daten stehen ausschließlich in der eigenen Sicherungsdatei, verschlüsselt mit Sicherungscode und Masterkey (AES-GCM).
- Zwischendurch wird verschlüsselt im Browser zwischengespeichert. Dauerhaft gesichert ist alles erst mit **Sicherung speichern**.

## Aktualisieren

Neue Version: `index.html` im Repository durch die neue Datei ersetzen (**Add file → Upload files**, gleicher Name), dann **Commit changes**. Die Daten bleiben davon unberührt.
