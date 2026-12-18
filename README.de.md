# CandyTool

[English](README.md) · **Deutsch**   |   Windows x64   |   Von CandyManHype

## Gute FPS und trotzdem Ruckler?

CandyTool blendet Bildzeiten, Temperaturen, Taktraten und Leistungsaufnahme direkt im Spiel ein. Vergleiche zwei Durchläufe derselben Szene und speichere die Einstellungen, die zu diesem Spiel passen. Du entscheidest, ob du zusätzlich Lüfter, Grafikkarte oder Beleuchtung steuern möchtest.

**[CandyTool für Windows herunterladen](https://github.com/CandyManHype/CandyTool/releases/latest/download/CandyTool-Setup.exe)**  ·  [Aktuelle Version](https://github.com/CandyManHype/CandyTool/releases/latest)  ·  **[Feedback geben](https://github.com/CandyManHype/CandyHub/issues/new?title=%5BCandyTool%5D%20)**

![Kachel-Overlay auf dunklem, hellem und buntem Hintergrund mit Beispielwerten für CPU, GPU und FPS](docs/overlay.png)

*Die Bilder zeigen Beispielkonfigurationen. Die aktuelle Version findest du unter [Releases](https://github.com/CandyManHype/CandyTool/releases/latest).*

*Dasselbe Overlay auf drei Hintergründen. Alle Messwerte im Bild sind simuliert.*

## So gehst du einem Ruckler nach

1. Wähle unter **Sensoren** zunächst FPS, 1%-Lows, Bildzeit, GPU-Auslastung und CPU-Temperatur. Die Bildzeit zeigt, wie lange ein einzelnes Bild braucht. Die 1%-Lows machen Einbrüche sichtbar, die im Durchschnitt untergehen können.
2. Wähle unter **Design** ein kompaktes Layout. Passe Schrift, Farben, Deckkraft, Breite und Position an. Speichere deine Variante oder wechsle zwischen Kacheln, Glasflächen, Telemetrie-Leiste und weiteren Designs.
3. Suche eine wiederholbare Spielszene. Zeichne einen Lauf per Benchmark-Tastenkürzel auf, ändere eine Einstellung und wiederhole die Szene. Vergleiche die nach Einstellungen gruppierten Läufe. Der Sitzungsbericht zeigt FPS-Verlauf und Temperaturspitzen.

## Eigene Einstellungen für jedes Spiel

| Funktion | Was du damit machst |
| --- | --- |
| Spielprofile | Verknüpfe Spiele mit Sensoren, Overlay-Designs und Lüfterprofilen. CandyTool kann beim Spielstart automatisch umschalten. |
| FPS-Limiter | Setze ein allgemeines Limit oder eines pro Spiel. Schalte es per Tastenkürzel um und verwalte unterstützte RTSS- oder NVIDIA-Optionen. |
| DLSS, FSR und XeSS | Prüfe die installierten Versionen. Sichere, tausche und restauriere kompatible Upscaler-Dateien und verwalte unterstützte NVIDIA-Treibervorgaben. Beachte vor einem Tausch die Spielregeln, besonders im Multiplayer. |
| Frame Generation | Vergleiche die angezeigte Bildrate mit den nativ berechneten FPS, sofern das Spiel Daten liefert. Geschätzte Werte erkennst du am ≈. |
| Sitzungsberichte | Sieh dir die letzte Sitzung an und vergleiche Benchmarks eines Spiels. Die Ergebnisse hängen von Szene, Hardware und Einstellungen ab. |

## Kühlung und Beleuchtung

**Lüfter und Pumpen.** Der Assistent hilft dir, unterstützte Ausgänge zu erkennen und Drehzahlsensoren zuzuordnen. Erstelle Temperaturkurven und wechsle zwischen einem leisen Desktop-Profil und einem Gaming-Profil. Du aktivierst die Steuerung für jeden Ausgang einzeln.

![Lüfterprofile und separate Ausgänge für simulierte Lüfter und eine Pumpe](docs/luefter.png)

**GPU-Tuning.** Passe auf kompatiblen Grafikkarten Leistungslimit, Takt und Spannungs-Frequenz-Kurve an oder nutze das Auto-Tuning. Prüfe nach Änderungen die Stabilität. Du kannst das Overlay auch mit deaktiviertem Tuning nutzen.

**RGB und Diagnose.** Synchronisiere kompatible Geräte oder lasse die Farbe einer Temperatur folgen. Der Systemcheck zeigt fehlende Rechte, Sensortreiber und Datenquellen. Manche Funktionen benötigen Adminrechte, passende Treiber oder Zusatzsoftware wie RTSS.

## Was läuft im Hintergrund?

Wähle im Tray **Overlay ein/aus** oder lege in den Einstellungen ein Tastenkürzel fest. Bei ausgeblendetem Overlay entfällt dessen Darstellung. Sensoren, Tastenkürzel und aktivierte Lüfter- oder RGB-Steuerungen können weiterlaufen. Bei aktiviertem GPU-Autostart kommt die separate Aufgabe für das Tuning hinzu. CandyHub kann geschlossen bleiben.

## Installation und Lizenz

Starte **CandyTool-Setup.exe** und öffne CandyTool im Windows-Startmenü. Du kannst CandyTool eigenständig oder über [CandyHub](https://github.com/CandyManHype/CandyHub/blob/main/README.de.md) installieren. Die Oberfläche startet auf Englisch. Unter **Settings** kannst du Deutsch wählen.

- **Einzellizenz** – Aktiviere deinen Schlüssel direkt in der jeweiligen App. Bisherige Einzelschlüssel bleiben gültig.
- **CandyHub-Lizenz** – Öffne in CandyHub **Lizenz verwalten**, gib deinen Schlüssel mit dem Anfang `CSU-` ein und wähle **Offline aktivieren**. Starte bereits geöffnete Apps neu. Der Schlüssel gilt für alle drei Apps auf diesem PC im selben Windows-Konto.
- **Noch kein Schlüssel?** Nutze die Anfrage im Freischaltfenster der jeweiligen App. Teile deine PC-Kennung nur privat. Für einen erneuten Download auf demselben PC brauchst du keinen neuen Schlüssel.

Die Updateprüfung unter dem Logo ruft die Version von GitHub ab. Die App prüft die Signatur der Versionsdaten und die Prüfsumme des Downloads.

## Was würdest du ändern?

**[Feedback geben](https://github.com/CandyManHype/CandyHub/issues/new?title=%5BCandyTool%5D%20)** · [Bisherige Meldungen](https://github.com/CandyManHype/CandyHub/issues)

Welches Spiel, welche Grafikkarte und welches Overlay-Design hast du verwendet? Wann trat das Problem auf und was änderte sich beim Ausblenden? Gib bitte auch die App-Version an.

Über **Feedback geben** unten links öffnest du einen Entwurf auf GitHub. Dabei gelangt der Text an GitHub und kann im Browserverlauf stehen. Prüfe ihn vor dem Absenden mit deinem GitHub-Konto. Das Issue ist öffentlich und wird mit KI ausgewertet. Antworten findest du direkt darunter. Bitte lass Schlüssel, PC-Kennungen, persönliche Daten, private Protokolle und Details zu Sicherheitslücken weg.

---

[CandyHub](https://github.com/CandyManHype/CandyHub/blob/main/README.de.md)  ·  [CandyTweak](https://github.com/CandyManHype/CandyTweaks/blob/main/README.de.md)  ·  [CandyRacing](https://github.com/CandyManHype/CandyRacing/blob/main/README.de.md)
