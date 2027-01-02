# Remi AI - Whitepaper

[Deutsch (Hier)] | [English](README-EN.md) | [Dokumentation](docs/index.md)

![Remi AI: Dein sozialer KI-Agent für Streaming, Chat und mehr](docs/bilder/titel-de.webp)

---

**Remi AI** ist ein sozialer KI-Agent mit Stimme, Gedächtnis und eigener
Persönlichkeit. Er hört auf Zuruf, liest den Chat mit, erinnert sich an die Leute
davor - und entscheidet selbst, ob, wann und wie er reagiert. Erprobt wird er
täglich im Live-Streaming, gebaut ist er [nicht nur dafür](#streaming-ist-der-referenzfall-nicht-die-grenze).

> ℹ️ **Dieses Repository ist Dokumentation, kein Programm.** Die Implementierung
> ist Closed Alpha und nicht öffentlich. Hier steht, wie das System aufgebaut
> ist, wie es mit Zuschauerdaten umgeht und warum die Steuerungsebene so
> entworfen wurde, wie sie entworfen wurde.

**Stand:** 02.01.2027 · beschreibt Remi AI **0.8.0.01738-alpha**. Ältere
Versionen können abweichen.

## Worum es hier geht

Zwei Themen, die bei Chat-Agenten selten zusammen behandelt werden:

**Sicherheit.** In einem öffentlichen Chat schreiben viele einander fremde
Menschen gleichzeitig in ein gemeinsames Kontextfenster. Die üblichen
Absicherungen von KI-Assistenten setzen einen wohlgesonnenen Nutzer voraus. Hier
ist feindlicher Input der Normalfall, nicht die Ausnahme.

**Datenschutz.** Ein Agent, der sich an Leute erinnert, speichert Daten über
Leute. Welche das sind, wie lange sie bleiben und was davon das Gerät verlässt,
sollte man nachlesen können, bevor man so etwas in einem Stream einsetzt.

| Seite | Inhalt |
| --- | --- |
| [Technik](docs/de/technik.md) | Das Steuerungsprotokoll, und warum das Modell nur vorschlägt |
| [Sicherheit](docs/de/sicherheit.md) | Bedrohungsmodell, Invarianten, Durchsetzung, Grenzen |
| [Daten](docs/de/daten.md) | Was gespeichert wird, was übertragen wird, Widerspruch |

## Was ist das?

Remi AI sitzt zwischen dem Chat-Frontend und den KI-Diensten und hält alles, was
Zustand hat: Gesprächsverlauf, Nutzerprofile, Moderationshistorie, Stream-Status
und Persona. Das Frontend liefert nur Ereignisse und führt Aktionen aus.

```text
   Client                      Remi AI                    KI-Dienste
   ──────                      ───────                    ──────────
   Chat rein         ──▶       Persona · Verlauf   ──▶    Antworttext
   Stream-Events     ──▶       Gedächtnis · Regeln ──▶    Sprachausgabe
   Timeout / Ban     ◀──       Sprachpfad
                               Mikrofon ──▶ ──▶ Lautsprecher
```

Der Server selbst hat **keine Plattform-Anbindung** - keine Kanäle, keine
Zugangsdaten, keine Schnittstelle zu Twitch, YouTube oder Discord. Auch was der
Betreiber selbst in der Weboberfläche schreibt, geht über den Client in den Chat.
Moderationsaktionen wandern über eine Warteschlange zum Client, der sie ausführt
und quittiert. Der Server könnte niemanden sperren, selbst wenn er wollte.

Das ist der Grund, warum die Anbindung austauschbar ist - und zugleich der
Grund, warum bestimmte Daten gar nicht erst entstehen.

### Was er tut

Knapp umrissen, damit die späteren Aussagen einzuordnen sind - was der Agent
kann, bestimmt, worüber Sicherheit und Datenschutz überhaupt zu reden haben.

| | |
| --- | --- |
| **Sprache** | Hört auf Tastendruck oder auf ein Aktivierungswort, erkennt das Gesagte lokal und antwortet gesprochen. Nach der Antwort bleibt das Mikrofon kurz offen, damit Rückfragen ohne erneuten Tastendruck gehen |
| **Chat** | Liest mit und antwortet nicht auf alles - nach Wahrscheinlichkeit, aber immer bei direkter Ansprache. Begrüßt Zuschauer beim ersten Auftauchen, fasst auf Anforderung zusammen |
| **Gedächtnis** | Ein gemeinsamer Gesprächsverlauf für Sprache und Chat, dazu Profile zu einzelnen Zuschauern. Beides fließt in jede Antwort ein. Daneben kann der Betreiber ein [privates Gespräch](docs/de/daten.md#das-private-gespräch-des-betreibers) mit dem Agenten führen, mit eigenem Verlauf |
| **Moderation** | Kann Verwarnung, Timeout, Bann und Begnadigung **vorschlagen**. Ausgeführt wird ausschließlich vom Client - der Server hat keine Plattformrechte. Sie ist eine eigene Erweiterung und lässt sich ganz abschalten |
| **Twitch-Befehle** | Mit der Twitch-Erweiterung kann der Agent auch von sich aus Umfragen, Vorhersagen und Ankündigungen starten, eigene Timeouts aufheben und auf Bitte von Streamer oder Mod Nachrichten anheften. Auch das führt der Client aus; jeder Befehl lässt sich einzeln abschalten |
| **Persona** | Wer der Agent ist, steht in einer austauschbaren Datei, lässt sich im laufenden Betrieb wechseln und [weitergeben](docs/de/daten.md#stimmen-und-personas-weitergeben) |

Die Moderation ist dabei der Teil mit Zähnen, und deshalb der Grund, warum die
[Sicherheitsseite](docs/de/sicherheit.md) so ausführlich ausfällt.

### Streaming ist der Referenzfall, nicht die Grenze

Live-Streaming ist der Einsatz, in dem Remi AI entstanden ist und täglich erprobt
wird - und der anspruchsvollste: viele fremde Sprecher gleichzeitig, Echtzeit, und
jeder Fehler ist sofort hörbar. Die Architektur selbst weiß davon nichts.
Austauschbar sind drei Dinge:

| Teil | Legt fest |
| ---- | --------- |
| **Persona** | Wer der Agent ist und wie er spricht |
| **Datenbanken** | Woran er sich erinnert |
| **Client** | Woher Ereignisse kommen und wer Aktionen ausführt |

Wer alle drei ersetzt, bekommt einen anderen Agenten auf derselben Maschinerie:

- **Smart Home** - ein Client an der Hausautomation, Persona und Datenbank auf
  Geräte und Gewohnheiten zugeschnitten. Für einen Sprachassistenten, der ohne
  Cloud auskommen soll, ist die lokale Spracherkennung der interessante Teil
- **Meetings** - derselbe Sprachpfad als Protokollant, die Datenbanken als
  wachsende Wissensbasis statt als Zuschauergedächtnis

Es gibt heute keinen zweiten Einsatzfall - das ist eine Entwurfseigenschaft,
kein Feature. Aber es erklärt, warum die Befehlsebene generisch gehalten ist und
die Client-Schnittstelle dokumentiert wird.

## Wie es lokal bleibt

Der Agent besteht aus vier Verarbeitungsstufen, die sich darin unterscheiden, ob
Daten das Gerät verlassen:

| Stufe | Wo | Verlässt Daten die Maschine? |
| --- | --- | --- |
| Spracherkennung | frei konfigurierbar, Vorgabe lokal | kommt darauf an - lokaler Erkenner: nichts. Cloud-Erkenner: der Ton selbst. Das Weckwort wird immer lokal erkannt |
| Gedächtnispflege | frei konfigurierbar, Vorgabe lokal, standardmäßig aus | kommt darauf an - lokal: nichts. Auf einem Endpunkt: je nach Aufgabe die Äußerung, ein ganzer Sitzungsabschnitt, der letzte Wortwechsel, die Figurenbeschreibung oder eine erfundene Anekdote |
| Haupt-Sprachmodell | frei konfigurierbar | nur bei Cloud-Anbieter - dorthin geht auch die Vorentscheidung im Chat (Regeln, die letzten 15 Einträge, die neue Nachricht), sofern sie keinen eigenen Endpunkt hat |
| Sprachausgabe | frei konfigurierbar | kommt darauf an - Cloud-Adapter: Text geht raus. Lokaler Adapter: nichts |

**Beide Enden der Skala lassen sich einstellen.** Zeigt die Konfiguration auf
ein selbst betriebenes Sprachmodell und eine lokale Stimme, verlässt bei
lokaler Erkennung - der Vorgabe - **nichts mehr** die Maschine, bis auf das
stündliche Nachsehen nach Updates für sich und seine Erweiterungen und eine tägliche Liste für die
Modellprüfung (ohne Nutzerdaten, aber mit IP-Adresse und Uhrzeit;
Einzelheiten in `docs/de/daten.md`). Zeigen
umgekehrt alle vier Stufen auf Dienste, verlässt praktisch alles das Gerät,
und zwar an **bis zu vier verschiedene Anbieter**: der Ton an den Erkenner,
der Verlauf an das Sprachmodell, der gesprochene Satz an die Stimme, und je
nach Aufgabe Abschnitte oder Erfundenes an die Gedächtnispflege.

Eines bleibt bauartbedingt lokal, auch dann: **das Weckwort.** Die Schleife,
die dauernd mithört, bekommt immer einen Erkenner auf dem Gerät - sonst ginge
jede Sprachregung im Raum hinaus. Ebenso die **Stimmprüfung**: das Stimmprofil
des Streamers - Zahlenreihen, keine Aufnahmen - entsteht und rechnet nur auf
dem Gerät.

„Gerät“ meint den Rechner, auf dem Remi AI läuft. Seit 0.6.8 kann das auch ein
**eigener Server** sein, mit dem sich Fenster und Browser verschlüsselt
verbinden; was dabei über die Leitung geht, steht ebenfalls auf der
[Datenseite](docs/de/daten.md#server-und-client).

Dazwischen liegt der Normalfall, und die Stufen sind einzeln einstellbar.
Details und die wichtige Einschränkung dazu - *was genau in einen Prompt
geht* - stehen auf der [Datenseite](docs/de/daten.md).

## Was dieses Repository nicht ist

- **Kein Quellcode.** Die Implementierung ist Closed Alpha.
- **Keine Installationsanleitung.** Es gibt hier nichts zu installieren.
- **Keine Schnittstellendokumentation.** Endpunkte, Parameter und Beispiele
  gehören zur Implementierung und stehen bewusst nicht hier.
- **Kein Angebot und kein Support.** Dies ist eine Beschreibung, keine Zusage.

Wer die Konzepte übernehmen möchte: die Ideen auf den drei Seiten sind nicht
geheim, und sie sind mit Absicht so aufgeschrieben, dass sie sich ohne diesen
Code nachbauen lassen.

## Lizenz

Die Texte in diesem Repository stehen unter
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Die
beschriebene Software und das Titelbild sind davon nicht erfasst.
