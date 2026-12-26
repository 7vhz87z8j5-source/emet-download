# Emet – dein KI-Client, der lokal läuft

Emet lässt Sprachmodelle direkt auf deinem Mac, iPhone, iPad oder Android-Gerät laufen: offline, ohne Konto, ohne Abo. **Deine Gespräche bleiben auf deinem Gerät.** Kein Tracking, keine Cloud-KI.

## Download für den Mac

**[Emet für Mac laden](https://github.com/7vhz87z8j5-source/emet-download/releases/latest/download/Emet-Mac.zip)**

1. Zip entpacken
2. `Emet.app` in den Ordner „Programme“ ziehen
3. Starten und ein Modell laden (Emet schlägt ein passendes für deinen Mac vor und lädt es auf Knopfdruck). Eine kurze Einführung zeigt dir in sechs Schritten das Wichtigste.

Die App ist signiert und von Apple notarisiert. Voraussetzung: Mac mit Apple-Silicon-Chip (M1 oder neuer). Empfohlen sind 16 GB Arbeitsspeicher.

## Emet auf dem Handy

- iPhone und iPad: [App Store](https://apps.apple.com/app/id6844931477)
- Android: [Google Play](https://play.google.com/store/apps/details?id=de.leventbiricik.emet)

Die Handy-Apps sind kostenlos nutzbar und haben zusätzlich Pro-Funktionen. Auf Wunsch verbinden sie sich mit deinem eigenen Mac, sodass dort ein größeres Modell antwortet.

## Was Emet kann

**Chatten und Arbeiten**
- Chat mit lokalen Sprachmodellen, mit Denkmodus, Formeln, Tabellen und Code
- Bilder und Fotos verstehen (mit Modellen, die Bilder können)
- Dokumente lesen (PDF, Word, Excel, Text) und zusammenfassen
- Websuche und Recherche, wenn du sie einschaltest (am Mac standardmäßig aus)
- Rechner und Auswertungen, die zuverlässig rechnen statt zu raten
- Artefakte: Emet baut kleine Seiten, Tabellen und Dokumente und zeigt sie direkt an

**Projekte und Gedächtnis**
- Projekte mit eigenem Projektmanager, Fäden, Unterlagen und Gedächtnis; Projekte lassen sich anpinnen
- Am Mac startet und verwaltet der Projektmanager Fäden (umbenennen, archivieren, löschen mit Rückfrage), hält Wichtiges zum Projekt fest und legt Erinnerungen und Routinen an
- Am Mac laufen Fäden gleichzeitig: je geladenem Modell einer (zum Beispiel zwei Modelle, zwei Fäden)
- Emet merkt sich Wichtiges über dich und deine Arbeit; du siehst es und kannst es ändern oder löschen
- Lange Chats werden automatisch in einem neuen Faden mit Übergabe fortgesetzt

**Sprache**
- Spracheingabe und Vorlesen, auch als Sprachmodus zum Zuhören unterwegs
- Auf dem iPhone als Widget

**Mac-Extras**
- Emet kann am Mac mit Werkzeugen arbeiten: Dateien lesen und schreiben, Befehle ausführen, den Bildschirm lesen und per nummerierten Kästchen klicken. Gefährliches fragt vorher nach, Dateiänderungen lassen sich rückgängig machen.
- Eingebauter Emet Browser: ein eigenes Fenster, in dem Emet Seiten öffnet, liest, klickt, Formulare ausfüllt und nach deiner Freigabe Dateien hochlädt. Vor Kaufen, Senden, Löschen und Abschicken (außer bei der Suche) fragt Emet nach, Passwörter, Kartendaten und Einmalcodes trägst du selbst ein. Der Schalter „Browser“ schaltet ihn ganz ab.
- Mitgelieferte Skills, die du einzeln an- und ausschalten kannst: Emet-Skills (zum Beispiel Recherche, Dokumente, Tagesüberblick, Gedächtnis aufräumen), die neue Gruppe „Helfer“ (The-Ultimate-Skill, unslop, grilling, Blender, Design prüfen, Dokument-Review) sowie Superpowers, Unreal und Meshy (Meshy braucht ein eigenes Konto, Unreal den geöffneten Editor)
- Weitere Skills (zum Beispiel von GitHub), selbst angelegte Skills und MCP-Plugins erweitern Emet
- Bilder erzeugen mit lokalen Bildmodellen (FLUX, Qwen-Image, Stable Diffusion und weitere)
- Programmieren: Emet baut kleine Programme, testet sie und bessert nach
- Zwei Motoren: MLX (von Apple, besonders schnell auf dem Mac) und llama.cpp (sehr breite Modell-Unterstützung)

## Welche Modelle laufen

Emet kennt viele Modelle und zeigt dir nur die, die auf deinem Gerät laufen. Eigene Modelle (GGUF und MLX) kannst du von Hugging Face laden.

| Gerät | Modellgrößen | Beispiele |
|---|---|---|
| iPhone / iPad | etwa 0,8 bis 4 Milliarden Parameter, je nach Gerät und Arbeitsspeicher | Qwen 3.5, Gemma 4, Apple Intelligence (wo vom Gerät angeboten) |
| Android | je nach Chip und RAM; schwache Geräte nutzen automatisch einen Sparmodus mit 0,8B bis 2B | Qwen 3.5, Gemma |
| Mac mit 16 GB | bis etwa 12 Milliarden Parameter | Gemma 4 12B, Qwen 3.5 9B und 4B |
| Mac mit 32 bis 48 GB | bis etwa 30 Milliarden Parameter | Muse Glimmer 1.5 30B, Qwen3.8 27B, Qwen3-Coder 30B |
| Mac mit 64 bis 96 GB | bis etwa 120 Milliarden Parameter | Qwen3-Coder-Next 80B, gpt-oss 120B |
| Mac mit 192 GB und mehr | 230 bis 1.000 Milliarden Parameter | MiniMax M2.1, GLM-4.7, Qwen3-Coder 480B, DeepSeek V3.1, Kimi K2.6 |

Wichtig zur Ehrlichkeit: Emet wird auf einem Mac Studio (M5 Max, 36 GB) entwickelt und dort mit Modellen bis 30 Milliarden Parameter genutzt. Die Einträge ab 80 Milliarden sind für größere Macs vorbereitet (Speichergrenzen, Chat-Vorlagen, Werkzeug-Format), aber noch nicht auf solcher Hardware ausprobiert. Emet blendet Modelle aus und sperrt sie, wenn der Arbeitsspeicher nicht reicht.

## Wie gut ist Emet?

Die Qualität kommt vom gewählten Modell, Emet sorgt dafür, dass sie sauber ankommt. Messwerte auf einem Mac Studio (M5 Max, 36 GB) mit Muse Glimmer 1.5 30B (MLX, 4 Bit):

- Etwa 24 Wörter-Bausteine (Tokens) pro Sekunde bei freiem Text, das ist flüssiger als schnelles Mitlesen.
- Mit „Vorausschreiben“ (ein kleines Hilfsmodell, lädt automatisch) etwa 46 bis 54 pro Sekunde bei Code und Folgefragen.
- Laden in 4 bis 11 Sekunden, Speicherbedarf rund 19 bis 22 GB.
- Folgefragen im selben Chat beginnen schnell, weil Emet bereits Gelesenes nicht neu einliest.
- In einem eigenen Test mit 36 Fragen (Wissen, Rechnen, Werkzeuge, Anweisungen befolgen) stieg die Trefferquote durch Verbesserungen an Emet von 29 auf 35 richtige Antworten.
- Ein Projekt mit vielen Unterlagen belastet das Modell weniger: Emet liest nur die passenden Stellen ein, der Speicherbedarf für den Kontext sank in unseren Messungen von 34 % auf 20 %.

Kleine Modelle am Handy sind deutlich schwächer als große Cloud-Dienste. Für Alltagsfragen, Texte, Übersetzungen, Zusammenfassungen und einfache Aufgaben reichen sie oft aus, für schwierige Aufgaben nimm am Mac ein größeres Modell. Antworten können falsch sein, bitte Wichtiges prüfen.

## Datenschutz

- Die Offline-Modelle verarbeiten alles auf deinem Gerät. Deine Gespräche bleiben bei dir.
- Kein Konto, kein Tracking, keine Analyse-Dienste, keine Cloud-KI.
- Chats, Projekte und Modelle kannst du jederzeit löschen.

Ehrlich dazu: Das Internet nutzt Emet nur, wenn du es auslöst: beim Laden von Modellen (Hugging Face), bei der Websuche (die Suchbegriffe gehen an den Suchdienst, „Web“ lässt sich ausschalten), beim Surfen im Emet Browser am Mac, beim optionalen Verbinden mit deinem eigenen Mac und, auf Android, bei der Spracheingabe über den Android-Dienst. 
Zum Emet Browser: Die besuchten Seiten sehen, was du oder Emet dort eingibt und hochlädt, wie bei jedem Browser. Die Namen der besuchten Seiten (Domains) werden beim DNS-Dienst Quad9 (9.9.9.9) nachgeschlagen, der Phishing- und Schadsoftware-Seiten sperrt. Quad9 sieht diese Domainnamen also. Ist Quad9 nicht erreichbar, wird der normale Namensdienst deines Netzes benutzt. Hat ein Chat den Browser benutzt, sind darin der Zugriff auf Dateien, Mails, Termine, Bildschirm, MCP-Plugins und andere Chats gesperrt, und mit dem Gedächtnis arbeiten nur Seiten, die du freigibst.

Mehr in der [Datenschutzerklärung](https://emet-ki.netlify.app/#datenschutz).

## Nutzung und Lizenzen

Kostenlos nutzbar. Weitergabe oder Verkauf der App ist nicht erlaubt. Die KI-Modelle (zum Beispiel von Qwen, Google Gemma, OpenAI, DeepSeek) stammen von Dritten, es gelten deren Lizenzen. Emet ist ein KI-Client und gibt keine Zusicherung zur Richtigkeit der Antworten.

Support und Fehler melden: in der App über „Problem melden“.
