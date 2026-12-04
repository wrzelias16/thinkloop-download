<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.png">
    <img src=".github/logo-light.png" alt="ThinkLoop AI" width="380">
  </picture>
</p>

<p align="center"><b>Lokale KI auf deinem PC.</b><br>Kein Konto bei einem KI-Anbieter, keine Cloud, keine Kosten – deine Chats verlassen den Computer nicht.</p>

<p align="center">
  <a href="https://github.com/wrzelias16/thinkloop-download/releases/latest"><img src="https://img.shields.io/github/v/release/wrzelias16/thinkloop-download?label=Version&color=3d8bff" alt="Version"></a>
  <a href="https://github.com/wrzelias16/thinkloop-download/releases"><img src="https://img.shields.io/github/downloads/wrzelias16/thinkloop-download/total?label=Downloads&color=2ea043" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/Status-Early%20Alpha-bb8009" alt="Early Alpha">
  <img src="https://img.shields.io/badge/KI-100%25%20lokal-a77bff" alt="100 % lokal">
</p>

<p align="center">
  <a href="https://github.com/wrzelias16/thinkloop-download/releases/latest/download/ThinkLoop-AI-Setup.exe"><img src="https://img.shields.io/badge/%E2%AC%87%20Herunterladen-ThinkLoop--AI--Setup.exe-1f6bff?style=for-the-badge" alt="Herunterladen"></a>
</p>

---

## About

ThinkLoop AI (früher *Synapse*) ist eine Desktop-App für Windows, mit der KI-Modelle **direkt auf deinem PC** laufen. Du lädst ein Modell einmal herunter – danach antwortet es ohne Internet, ohne Abo und ohne dass deine Texte irgendwohin geschickt werden.

- **Chat** – ein Modell, schnelle Antworten.
- **Expert** – ein *Lead* setzt die Aufgabe um, ein *Reviewer* prüft das Ergebnis, bevor du es siehst.
- **Modelle von Google, Alibaba, Mistral, IBM, Microsoft und OpenAI** – mit einem Klick laden, jeder Download wird per Prüfsumme kontrolliert.
- **Eigene Modelle** – jedes GGUF-Modell von Hugging Face per Link hinzufügen.

## Status

<p>
  <img src="https://img.shields.io/badge/Funktionen-56%25-555?labelColor=555&color=bb8009" alt="Funktionen 56 %">
  <img src="https://img.shields.io/badge/fertig-78-2ea043" alt="78 fertig">
  <img src="https://img.shields.io/badge/in%20Arbeit-5-d29922" alt="5 in Arbeit">
  <img src="https://img.shields.io/badge/geplant-56-3d444d" alt="56 geplant">
  <img src="https://img.shields.io/badge/Chat--Modelle-13-3d8bff" alt="13 Chat-Modelle">
  <img src="https://img.shields.io/badge/Engine-llama.cpp-555" alt="Engine llama.cpp">
  <img src="https://img.shields.io/badge/Kosten-0%20%E2%82%AC-2ea043" alt="0 €">
</p>

<img src=".github/status.svg" alt="Status der Funktionen" width="100%">

## Installieren

1. **[ThinkLoop-AI-Setup.exe herunterladen](https://github.com/wrzelias16/thinkloop-download/releases/latest/download/ThinkLoop-AI-Setup.exe)** und ausführen.
   Windows warnt evtl. *„Der Computer wurde durch Windows geschützt“* → **Weitere Informationen** → **Trotzdem ausführen** (die App ist noch nicht signiert).
2. Beim ersten Start Vor- und Nachnamen eingeben und auf die Freigabe warten.
3. **Einstellungen › Dieser PC** → Engine einrichten (wird für deine Grafikkarte vorgeschlagen).
4. **Einstellungen › Modelle › Entdecken** → ein Modell laden. Für den Anfang: **Qwen 3.5 4B** (3,2 GB).

Updates kommen danach von selbst: Über *Einstellungen* erscheint **„Neue Version … verfügbar“** – ein Klick, fertig.

## Modelle

| Firma | Modelle | Download |
|---|---|---|
| **Alibaba** | Qwen 3.5 4B · Qwen 3.5 9B · Qwen 3.8 27B | 3,2 – 19 GB |
| **Google** | Gemma 4 E2B · E4B · 12B · 26B A4B | 4 – 15 GB |
| **Mistral** | Ministral 3 8B · 14B | 5,6 – 8,5 GB |
| **IBM** | Granite 4.2 8B | 5 GB |
| **Microsoft** | Phi-4 14B | 7,9 GB |
| **OpenAI** | gpt-oss 20B | 11 GB |
| **Thinking Machines** | Inkling 2 Mini | 17 GB |

Die App zeigt bei jedem Modell, ob es in deinen Grafikspeicher passt.

## Was dein PC braucht

| | Mindestens | Gut |
|---|---|---|
| System | Windows 10/11, 64 Bit | |
| Grafikkarte | keine (dann nur kleine Modelle, langsam) | NVIDIA, AMD oder Intel mit 8 GB+ Grafikspeicher |
| Arbeitsspeicher | 8 GB | 16 GB+ |
| Speicherplatz | 5 GB frei | 30 GB+ für mehrere Modelle |

## Neu in 0.2.3

- **Expert arbeitet in deinem Ordner:** Ordner wählen, dann liest und ändert die KI dort Dateien und führt Befehle aus – vorher fragt sie nach (Löschen und gefährliche Befehle immer). Jede Änderung lässt sich zurücknehmen.
- **Terminal** (PowerShell) rechts neben dem Chat.
- Die Subagents im Expert-Modus sind dafür raus.

## Neu in 0.2.2

- Das Programm heißt jetzt auch auf dem PC **ThinkLoop AI** – Chats und Modelle bleiben beim Update erhalten.
- Aufgeräumte Seitenleiste: Chat und Expert als Symbole oben, Kategorien zum Einklappen, neue Kategorie per Rechtsklick.
- Fragen der KI kommen als Karte zum Anklicken – auch, wenn du dir ein Quiz stellen lässt.
- Kleine Modelle schreiben Rezepte, Listen und Texte nicht mehr in Code-Felder.
- Updates zeigen sich nur noch ruhig unten links, ohne Hinweis-Fenster.
- Ruhigere Schrift überall.

## Neu in 0.2.1

- Neuer Name überall: **ThinkLoop AI** (Startmenü, Installer, Texte).
- Logo in der App (fehlte in 0.2.0).
- Mehr Schutz: Die Freigabe lässt sich nicht mehr umgehen.

## Neu in 0.2.0

- **Nur noch lokale KI** – Claude, ChatGPT und Gemini sind raus, alles läuft auf deinem PC.
- Neuer Name und neues Design: **ThinkLoop AI**.
- Modelle laden, verwalten und einstellen (Kontext, Nachdenken, Name) direkt in der App.
- Rückfragen-Karten, Code mit Syntax-Farben, neue Tabellen, Suche mit `Ctrl K`.

## Datenschutz

Chats, Projekte und Anhänge liegen nur auf deinem PC. Die Modelle rechnen auf deiner Grafikkarte – nichts davon geht an einen KI-Anbieter. Internet braucht die App nur zum Herunterladen von Modellen und Updates und für die Anmeldung beim Start.

## Screenshots

<p align="center"><img src=".github/start.png" alt="Startseite" width="820"></p>
<p align="center"><img src=".github/modelle.png" alt="Modelle entdecken" width="820"></p>

---

<p align="center"><sub>In diesem Repo liegen nur die fertigen Installer. Fragen und Fehler direkt an Elias.</sub></p>
