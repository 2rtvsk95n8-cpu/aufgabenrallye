# Aufgabenrallye – Mathe-Arbeitsheft und Fachbuch SHK

Web-App für den Unterricht. Die Schüler scannen einen QR-Code, bearbeiten die ausgewählten Aufgaben, sammeln Punkte und helfen sich gegenseitig über die **Hilfeampel**.

- **Mathe-Arbeitsheft** „Metalltechnik – Technische Mathematik Grundbildung“: 61 Kapitel, 669 automatisch geprüfte Ergebnisse.
- **Fachbuch SHK Lernfelder 1–15**: 71 Kapitel mit 766 Fragen „Zur Wiederholung“, 417 „Zur Vertiefung“ und 305 „Zur Berechnung“.
- Alle Seitenzahlen gelten für die neueren Auflagen der Schüler (Lösungsheft/6. Auflage + 2).

## Online stellen (GitHub Pages)

Die Seite läuft unter `https://2rtvsk95n8-cpu.github.io/aufgabenrallye/`.

## Im Unterricht

| Wer | Adresse |
|---|---|
| Lehrkraft (Beamer) | `https://2rtvsk95n8-cpu.github.io/aufgabenrallye/lehrer.html` |
| Schüler | QR-Code vom Beamer scannen oder Startseite öffnen und Raumcode eingeben |

- **Aufgaben auswählen:** Unter „Aufgaben dieser Runde“ auf **Auswählen …** klicken. Oben zwischen **Mathe-Arbeitsheft** und **Fachbuch SHK** wechseln (beides lässt sich mischen).
  Wählbar sind ganze Bereiche bzw. Lernfelder, Kapitel, beim Fachbuch die Blöcke W/V/B und über **▾** einzelne Aufgaben.
- **Namen:** Schüler geben einmal ihren richtigen Vornamen ein (sieht nur die Lehrkraft) und wählen ein Pseudonym aus einer festen Liste. Jede/r entscheidet selbst, ob in der Klasse der Vorname oder das Pseudonym erscheint.
  Vorname und Punkte werden verschlüsselt übertragen; nur der Lehrer-Browser kann sie lesen.
- **Beamer:** QR-Code, **Top 5** und **Hilfeampel**. Mehr Leistungsdaten erscheinen dort nicht.
- **Lehreransicht (privat):** Vornamen, Punkte, Hilfen, Ampel und die Antworten jeder Person. Nicht am Beamer öffnen.
- **Hilfeampel:** Rot = Hilfe benötigt (selbst angetippt oder nach zwei falschen Ergebnissen), Gelb = in Arbeit, Grün = erledigt. Wer überall Grün hat, bekommt einen Hinweis, wer noch Hilfe braucht.
- **Aufgaben-Paket:** Aufgabentexte, Musterlösungen und Hilfen liegen **nicht** in diesem Repository. Die Lehrkraft lädt die Datei `Aufgabenrallye-Paket.json` in der privaten Lehreransicht.
  Die App verteilt dann die Aufgabentexte und Hilfen im Raum und die Antworten erst nach „Lösungen anzeigen“.
  Das Paket enthält:
  - die Aufgabentexte des Mathe-Arbeitshefts und die Fragentexte des Fachbuchs;
  - Musterlösungen aus dem Löser (Vertiefung und Berechnung);
  - für Wiederholungsfragen eine automatisch herausgesuchte Fundstelle aus dem Fachbuch;
  - Hilfen aus dem Fachbuch (Seite und Abschnitt, Lückentext).
- **Der Raum bleibt erhalten.** Lädt man die Lehrer-Seite neu, gelten derselbe Raumcode und derselbe QR-Code weiter. „Neuen Raum erstellen“ erzeugt einen neuen.
- **Neue Runde** setzt alle Punkte auf 0, der Raum bleibt.
- **Hilfen freigeben / Lösungen anzeigen** gilt sofort auf allen Handys.
- **Hinweis an alle** blendet einen Text auf allen Handys ein. Wer das Feld leer sendet, blendet den Hinweis wieder aus.
- **×** neben einem Namen entfernt die Person, zum Beispiel bei einem unpassenden Namen.

### Punkte
- Fachbuch-Fragen: „Fertig“ = 5 P (jede Hilfe −1 P). Nach der Lösungsfreigabe prüfen die Schüler selbst: richtig +5 P, teilweise +2 P.
- Mathe: Jedes Ergebnis bringt 10 Punkte, eine Formel-Auswahl (Umstellen von Formeln) 5 Punkte. Die Punkte richten sich nach der aktuellen Auswahl.
- Volle Punktzahl gibt es für ein richtiges Ergebnis beim ersten Versuch.
- Ein Fehlversuch kostet 20 % der Punkte. Hilfe 1 kostet ebenfalls 20 %, Hilfe 2 weitere 30 %.
- Mindestens 20 % der Punkte bleiben immer.
- Ungültige Eingaben (keine Zahl) kosten nichts.

### Eingaben
- Zahlen mit Komma oder Punkt, Brüche als `3/4` oder `2 3/8`, Winkel als `37°50'` oder Dezimalzahl, Verhältnisse als `1:4`, kleine Zahlen als `1,74e-3`.
- Beim Erweitern und Kürzen muss der Bruch genau in der verlangten Form eingegeben werden.

### Toleranzen
- Rechenergebnisse dürfen je nach Aufgabe etwa 0,2–1,5 % abweichen (Rundung, π = 3,14). Bei Prüfmaßen und Umrechnungen ist die Toleranz sehr klein.
- Bei zeichnerischen Lösungen und Diagrammwerten gilt eine größere Spanne (3–5 %).
- Wo das Buch mit g ≈ 10 m/s² rechnet, zählt auch das Ergebnis mit g = 9,81 m/s².
- Bei Pyramidenstumpf und Kegelstumpf zählen sowohl das Ergebnis der Näherungsformel (Buch) als auch das exakte Ergebnis.
  Beim Kegelstumpf: ≈ 1,6 m³ mit Näherung, ≈ 1,19 m³ exakt.
- Für Tabellenbuch-Werte gilt jeweils eine kleine Spanne.

## Vor der ersten Stunde testen

Lehrer-Seite im Schul-WLAN öffnen und prüfen, ob unter den Einstellungen bei mindestens einem Server ein **✓** steht. Danach mit einem Handy beitreten.
Die App nutzt drei kostenlose öffentliche Server gleichzeitig: HiveMQ (Port 8884), EMQX (Port 8084) und Eclipse (Port 443).
Steht überall „–“, blockiert vermutlich die Schul-Firewall die Server. Dann die IT bitten, diese Server freizugeben.

## Datenschutz

Im Raum sichtbar sind nur der angezeigte Name (Pseudonym oder freiwillig der Vorname), die Ampelfarben und die Top 5.
Der richtige Vorname, die Punkte und die Antworten werden mit dem Schlüssel des Lehrer-Browsers verschlüsselt.
Der Schlüssel liegt nur in diesem Browser. Ein neuer Browser oder Rechner bedeutet einen neuen Raum.
Alles andere bleibt auf dem jeweiligen Gerät: Eingaben, Fortschritt und Lösungen.
Die Seite lädt keine externen Schriften und keine Tracker.

## Hinweise

- Die Ergebnisse werden auf dem Handy geprüft. Die Lösungen liegen dort verschlüsselt vor, sind für sehr findige Schüler aber auslesbar.
- Die Seite funktioniert nur online über die GitHub-Pages-Adresse. In einer Vorschau oder als lokale Datei zeigt sie einen Hinweis statt des QR-Codes.

---

# Begleit-App zum Fachbuch-Begleitheft (Kap. 1–5)

**Adresse für Schüler:** <https://2rtvsk95n8-cpu.github.io/aufgabenrallye/arbeitsheft.html>
**Lehreransicht:** <https://2rtvsk95n8-cpu.github.io/aufgabenrallye/arbeitsheft.html?lehrer>

Die App gehört zum Arbeitsheft „Begleitheft zum Fachbuch, Kapitel 1 bis 5“ (Anlagenmechaniker SHK, BBS Ammerland).
Das Heft wird als PDF auf dem iPad mit Stift oder Finger bearbeitet; QR-Codes und „▶ App“-Links im Heft öffnen die passende Stelle der App (`#k=2` für ein Kapitel, `#a=2.4.1` für einen Abschnitt).

## Für Schüler: eigenes Konto
- Beim ersten Öffnen legen die Schüler ein Konto an: **Benutzername** (Vor- und Nachname) und ein **eigenes Passwort** (mindestens 6 Zeichen). Ein Klassencode ist nicht nötig.
- Danach melden sie sich auf jedem Gerät mit diesen Daten an; der Arbeitsstand wird gespeichert und zwischen den Geräten abgeglichen (je Aufgabe gilt der jüngere Stand). Auf dem eigenen iPad bleibt man angemeldet, auch offline.
- Aufgaben abhaken: offen – in Arbeit – erledigt.
- Drei Hilfe-Stufen je Aufgabe: **Fundstelle** (Abschnitt im Fachbuch, Tabellenbuch), **Suchbegriffe** aus dem Fachbuch-Abschnitt, **Denkanstoß**.
  Stufe 1 ist immer frei, Stufe 2 und 3 sowie die Ergebnisprüfung nach einmaliger Eingabe des Klassen-Passworts.
- Rechenergebnisse prüfen (Komma oder Punkt, Einheit darf mit eingegeben werden).
- Lösungen erscheinen erst, wenn die Lehrkraft ein Kapitel freigibt oder einen Lösungscode nennt.
- „Mein Konto“: Passwort ändern, Abmelden (löscht die Daten auf dem Gerät, der Stand bleibt gespeichert).

## Klasse und Arbeitsstand (Lehreransicht)
- Lehrkraft öffnet `arbeitsheft.html?lehrer` und meldet sich mit dem Lehrer-Passwort aus dem Lösungsheft an. Sie sieht alle angemeldeten Schüler und kann sie in Klassen (z. B. „AMS 1a“) einsortieren, um die Übersicht zu filtern. Mehrere Lehrkräfte mit demselben Lehrer-Passwort sehen dieselben Schüler.
- **Klassenübersicht:** erledigte Aufgaben je Kapitel und gesamt, aktuelle Aufgabe, richtige Rechenergebnisse, genutzte Hilfen, „braucht Hilfe“, zuletzt aktiv (grüner Punkt = in den letzten 10 Minuten). Klick auf einen Namen zeigt alle Aufgaben einzeln und erlaubt **Passwort zurücksetzen**. Export als CSV (Excel).
- **Kapitel im Detail:** Matrix Schüler × Aufgaben mit Hilfeampel; Klick zeigt Aufgabe, Hilfen und Lösung.
- **Freigaben** in der Übersicht: Spalte „Freigaben“ mit H (Hilfen 2 und 3 und Ergebnisprüfung, ohne Klassen-Passwort) und 1–5 (Lösungen je Kapitel). Die Zeile „Für alle Schüler“ gilt für alle, ein Klick in der Zeile eines Schülers schaltet nur für ihn frei oder sperrt (lila Strich = abweichend). Die Freigabe wird für jedes Konto einzeln mit dessen Schlüssel verschlüsselt übertragen.
- „Hinweis an alle“, Beamer-Ansicht mit QR-Code, Fortschritt je Abschnitt und Top 5 (Pseudonyme).
- Der Stand wird übertragen, sobald das Schülergerät online ist, und bleibt im Browser der Lehrkraft gespeichert.
- **Sicherung:** Die Konten liegen verschlüsselt als „retained“ Nachrichten auf den öffentlichen MQTT-Servern. Diese garantieren keine dauerhafte Speicherung; deshalb hebt der Lehrer-Browser eine verschlüsselte Kopie jedes Kontos auf und stellt fehlende Konten beim Öffnen der Lehreransicht automatisch wieder ein. Unter „Verwalten“ lässt sich zusätzlich eine Sicherungsdatei speichern und wieder einspielen.

## Datenschutz und Daten
- Der Vorname wird mit dem Schlüssel des Lehrer-Browsers verschlüsselt, die Klasse sieht nur Pseudonyme.
- Hilfen, Ergebnisse und Lösungen liegen AES-verschlüsselt in der Seite (Klassen-Passwort bzw. Lösungscode je Kapitel).
- Der Arbeitsstand eines Kontos ist mit einem zufälligen Schlüssel verschlüsselt; dieser ist mit dem Schülerpasswort (PBKDF2) und zusätzlich für die Lehrkraft (ECDH) verschlüsselt – so kann die Lehrkraft ein vergessenes Passwort zurücksetzen. Das Passwort selbst wird nirgends gespeichert.
  Freigaben im Live-Raum werden mit dem Klassen-Passwort verschlüsselt verschickt.
- Zugangsdaten stehen im Lösungsheft (Teil für Lehrkräfte), nicht in diesem Repository.
- Server und Firewall-Hinweise wie bei der Aufgabenrallye (oben).

## Server und Schulnetz (Begleit-App)
Die Begleit-App nutzt vier öffentliche MQTT-Server gleichzeitig; ein erreichbarer Server genügt:

| Server | Adresse | Port |
|---|---|---|
| Eclipse | `wss://mqtt.eclipseprojects.io/mqtt` | 443 |
| TBMQ (Live-Demo) | `wss://demo.tbmq.io/mqtt` (Benutzer `demo`) | 443 |
| HiveMQ | `wss://broker.hivemq.com:8884/mqtt` | 8884 |
| EMQX | `wss://broker.emqx.io:8084/mqtt` | 8084 |

Schulnetze lassen meist nur Port 443 durch; die beiden ersten Server laufen über diesen Port. Falls trotzdem keine Verbindung zustande kommt, muss die IT ausgehende WebSocket-Verbindungen (wss) über Port 443 zu `mqtt.eclipseprojects.io` und `demo.tbmq.io` erlauben. In der App zeigt „Mein Konto → Verbindung prüfen“ bzw. in der Lehreransicht ein Klick auf den Verbindungsstatus, welche Server erreichbar sind.
Die Lehreransicht stellt Konten, die auf einem Server fehlen, gezielt auf diesem Server wieder ein.
