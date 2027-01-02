# Daten

[Deutsch (Hier)] | [English](../en/data.md) | [Übersicht](../index.md)

---

Ein Agent, der sich an Leute erinnert, speichert Daten über Leute. Diese Seite
sagt, welche das sind, wie lange sie bleiben, und was davon die Maschine
verlässt.

## Was gespeichert wird

Fünfzehn Kategorien, in der Vorgabe alle lokal als Dateien auf der Maschine des
Betreibers (siehe [Wo die Daten liegen](#wo-die-daten-liegen)):

| Kategorie | Inhalt |
| --- | --- |
| **Gesprächsverlauf** | Was gesagt und geantwortet wurde, mit Absender und Zeitpunkt. Sprache und Chat teilen sich einen Verlauf. Seit 0.8.0.01115-alpha stehen auch Ereignisse darin, auf die der Agent reagiert. Bei einem Raid sind das der **Name des Kanals** und dessen öffentliche Angaben: Spiel, Beschreibung, Schlagwörter und Link. Seit 0.8.0.01322-alpha wählt der Betreiber je Befehl und je eigenem Skript, ob Auslöser und Antwort hineinkommen; zum Auslöser gehört, **wer** den Befehl gegeben hat. Seit 0.8.0.01738-alpha stehen auch Ankündigungen im Kanal darin und, solange der Betreiber es nicht abschaltet, Umfragen und Vorhersagen mit Titel, Antworten und Ergebnis, aber **ohne die Abstimmenden**: Die erfährt Remi AI nicht |
| **Tagebuch** | Die verdichtete Fassung älterer Gesprächsabschnitte: eine kurze Erzählung aus Sicht des Agenten, dazu Stichpunkte - Themen, Stimmung, was offen blieb und was davon seither erledigt ist. **Stark verdichtet:** ein Abschnitt von bis zu rund 50 000 Wortbestandteilen wird zu einigen hundert, Einzelheiten wie Vorlieben gehen dabei unter. Wer im Gespräch vorkam, kann darin unter seinem Anzeigenamen genannt sein |
| **Privates Gespräch 1:1** (nur wenn genutzt) | Was der **Betreiber** unter vier Augen mit dem Agenten schreibt oder spricht, mit eigenem Verlauf, Tagebuch und Archiv, getrennt vom öffentlichen Gespräch. Zuschauer schreiben dort nicht mit, können darin aber vorkommen, siehe [unten](#das-private-gespräch-des-betreibers) |
| **Zuschauerprofile** | Anzeigename, bevorzugte Anrede, hinterlegtes Geschlecht, optional Geburtstag, die gewünschte Sprache der Anrede, der Zeitpunkt der letzten Nachricht, dazu kategorisierte Merkmale („mag Katzen"), ein Freitextfeld und eine Einstufung der Person durch den Agenten (etwa *vertraut*, *fremd*, *skeptisch*). Dazu drei **Zeitstempel**: wann jemand zum ersten Mal auftrat, wann er zuletzt begrüßt wurde und wann zuletzt zum Geburtstag gratuliert wurde |
| **Moderationsvorgänge** | Verstöße mit Zeitpunkt, Grund und ausgelöster Maßnahme, dazu eine Eskalationsstufe und der Zeitpunkt, zu dem sie zuletzt geändert wurde |
| **Gemeinschaftswissen** | Fakten über die Community als Ganzes, nicht einer Person zugeordnet |
| **Erfundene Vergangenheit** | Die Hintergrundgeschichte der Persona: Anekdoten, die der Agent selbst erfunden und als solche ausgezeichnet hat, damit er sich später nicht widerspricht. Sie betreffen die Figur, nicht die Zuschauer - als Person kommt darin in der Regel nur der Streamer vor, der im Systemprompt als ihr Gegenüber hinterlegt ist (etwa: wie sich beide kennengelernt haben) |
| **Stimmprofil** (optional) | Zahlenreihen, die die Stimme des **Streamers** beschreiben - errechnet aus sechs Aufnahmen, die er beim Einrichten selbst spricht. **Die Aufnahmen selbst werden nicht gespeichert**, nur diese Zahlen. Sie sind biometrische Daten (DSGVO Art. 9). Zuschauer betrifft das Profil nie; ihre Stimmen werden geprüft, aber nicht festgehalten, siehe [unten](#die-stimmprüfung-bleibt-auf-dem-gerät). Zur Gegenprobe kommen Zahlenreihen fremder Stimmen aus einem offenen Korpus dazu |
| **Eigene Stimme der Sprachausgabe** (optional) | Eine kurze Aufnahme (3 bis 30 Sekunden) samt Wortlaut, nach der die lokale Sprachausgabe klingt, wenn der **Betreiber** eine selbst aufnimmt, einliest oder künstlich erzeugt. Von einer eingelesenen Aufnahme wird nur der Ton abgelegt, Angaben darin wie Name oder Programm nicht. Spricht darin eine echte Person, sind es deren personenbezogene Daten, und der Betreiber braucht ihre Erlaubnis; prüfen kann Remi AI das nicht. Die Aufnahme bleibt auf dem Rechner, auf dem Remi AI läuft, bis der Betreiber sie selbst [weitergibt](#stimmen-und-personas-weitergeben) |
| **Werte aus dem Stream** (optional) | Was der Betreiber die Chat-Anbindung eigens melden lässt, etwa ein Zähler oder ein Ziel: bis zu 50 kurze Texte. Lässt er Namen melden, zum Beispiel den des letzten Followers, stehen sie dort im Klartext |
| **WebUI-Konto** (optional) | Das Konto des **Betreibers** für die Weboberfläche auf anderen Geräten im Heimnetz: Kontoname, das Passwort nur als scrypt-Hash mit Salz. Je angemeldetem Gerät eine Sitzung: der SHA-256 ihrer Kennung (nie die Kennung selbst), Browser und System (etwa „Chrome · Windows“), Zeitpunkt der Anmeldung und der letzten Nutzung. Bis das Konto angelegt ist, liegen Name und Passwort eines vorläufigen Admins im Klartext in einer Datei, die nur der eigene Benutzer lesen kann. Zuschauer betrifft das nie |
| **Sperrliste der Weboberfläche** (nur mit Reverse Proxy) | Netzadressen (eine IPv4-Adresse oder ein IPv6-Netz) von Geräten, die sich **von außen** mit falschem Passwort oder Schlüssel an der Weboberfläche anzumelden versuchten, mit Stufe und Zeitraum der Sperre; dazu Netze und ganze Länder, die der Betreiber von Hand sperrt, mit seiner Notiz. Das sind **mögliche Angreifer, keine Zuschauer**: Chatnutzer erreichen Remi AI über die Plattform und Streamer.bot, ihre IP-Adressen sieht der Server nie. Die Liste ist mit keinem Zuschauerprofil verknüpft |
| **Gelöschte und umbenannte Personen** | Je Löschung oder Umbenennung der Zeitpunkt und eine gesalzene Kennung des Namens (bei einer Umbenennung beider Namen), nicht der Name selbst. Damit bringt ein älteres [Backup](#das-volle-backup) niemanden zurück, der inzwischen gelöscht wurde oder widersprochen hat. Nur solange eine Löschung oder ein Widerspruch noch nicht in allen Kopien angekommen ist, steht der Name im Klartext auf einer Merkliste |
| **Gespeicherter Prompt** (nur auf Klick) | Die letzte Anfrage an das Haupt-Sprachmodell im Wortlaut, wenn der Betreiber sie zur Fehlersuche speichert - mit Verlauf und Profilauszügen, siehe [unten](#was-in-den-prompt-geht) |
| **Betriebsprotokolle** | Ablauf des Betriebs - was fehlschlug, was ausgelöst wurde. Gesprächsinhalte stehen dort nicht, siehe [unten](#betriebsprotokolle) |

Bezeichner sind die Anzeigenamen aus dem Chat. Es werden keine Klarnamen,
E-Mail-Adressen, Zahlungsdaten oder Plattform-Identifikatoren erhoben - der
Server hat zu alldem gar keinen Zugang, siehe [Datensparsamkeit](#datensparsamkeit-im-entwurf).
Eine Ausnahme liegt **außerhalb** des Agenten: für die freiwillige Verknüpfung
nach einer Umbenennung (siehe unten)
merkt sich die Chat-Anbindung auf dem Rechner des Streamers (Streamer.bot) je
Plattform-Kennung den zuletzt gesehenen Anzeigenamen. Die Kennung selbst
erreicht den Agenten nie.

**Auch in den Einstellungen stehen Namen:** die Twitch-Konten des Streamers und des
Agenten und eine Liste von Konten, die der Agent nicht beachtet. Gedacht ist sie für andere
Bots; der Betreiber kann aber jeden Namen eintragen. Nachrichten von dort erreichen nach dem
[Koppeln](sicherheit.md#zwei-schlüssel-statt-einem) den Server und werden verworfen, ohne in den
Verlauf zu kommen.

Daneben liegt ein weiterer Datenbestand, der hier nur der Vollständigkeit halber
steht: der **Zustand des Agenten selbst** - seine Stimmung, sein Energieniveau,
seine aktuelle Tätigkeit, dazu Kennzahlen des laufenden Streams. Er enthält
keine personenbezogenen Daten und taucht deshalb in den folgenden Abschnitten
nicht mehr auf. Wie er entsteht und warum es ihn gibt, steht bei der
[Rückkopplung](technik.md#die-rückkopplung).

### Wo die Daten liegen

Der Betreiber wählt die Ablage. In der Vorgabe sind es einzelne Dateien, auf
Wunsch eine Datenbankdatei (SQLite) oder ein Datenbankserver:

- **Dateien, SQLite oder ein von Remi AI selbst betriebenes PostgreSQL:** alles
  bleibt auf dem Rechner. Diesen Datenbankserver erreicht nur der Rechner
  selbst.
- **Ein eigener Datenbankserver** (PostgreSQL oder MariaDB): Verlauf, Tagebuch,
  Profile, Moderationsvorgänge, erfundene Vergangenheit und Archive liegen
  dort, wo er steht. Um Zugriff, Verschlüsselung und Sicherungen kümmert sich,
  wer ihn betreibt. Steht er bei einem Hoster, haben die Daten das Gerät
  verlassen.

Das private Gespräch 1:1 liegt bei jeder Ablage in einer eigenen Datei auf dem
Rechner, auf dem Remi AI läuft, nie auf einem eigenen Datenbankserver.

**Zu jeder Ablage gehören Kopien.** Von jeder Datei bleibt die vorige Fassung,
von einer Datenbank eine tägliche Sicherung. Nach einem Wechsel der Ablage oder
dem Einspielen eines Backups bleibt der alte Bestand eine Zeit lang liegen,
siehe [Wie lange](#wie-lange). Das Stimmprofil ist davon ausgenommen.

## Wie lange

| Kategorie | Aufbewahrung |
| --- | --- |
| Gesprächsverlauf | bis zu einem einstellbaren Umfang. Ist er erreicht, wird der ältere Teil zu einem Tagebucheintrag verdichtet und aus dem Verlauf genommen; der Wortlaut liegt danach im Archiv, bis Verlauf und Archiv zusammen einen einstellbaren Gesamtumfang überschreiten, mindestens aber eine Frist (Vorgabe 14 Tage), und wird dann gelöscht, das Älteste zuerst. In der Vorgabe ist der Gesamtumfang so groß wie der Verlauf selbst: nach der Frist bleibt dann höchstens so viel Wortlaut im Archiv, wie zusammen mit dem Verlauf in diesen Umfang passt. Wird Remi AI länger nicht benutzt, bleibt dieser Rest auch über die Frist hinaus liegen, bis der Verlauf wieder wächst |
| Tagebuch | unbefristet. Einträge, die älter als eine Woche sind (einstellbar), werden zu einem Rückblick zusammengefasst; die ersetzten Einträge liegen eine Frist im Archiv und werden dann gelöscht, der Rückblick bleibt |
| Privates Gespräch 1:1 | dieselben Fristen wie Gesprächsverlauf und Tagebuch. „Gespräch leeren“ in der Weboberfläche löscht alles auf einmal, samt der täglichen Sicherung und dem Bestand von vor einem eingespielten Backup |
| Zuschauerprofile | unbefristet, bis der Betreiber löscht oder die betroffene Person widerspricht. Geht ein Name an jemand anderen, wird das Profil des Vorgängers beiseitegelegt und **nach 180 Tagen gelöscht**, wenn er es nicht zurückholt (siehe [Widerspruch](#widerspruch)) |
| Moderationsvorgänge | die Eskalationsstufe sinkt zeitgesteuert von selbst; die Vorgänge selbst bleiben |
| Gemeinschaftswissen | unbefristet |
| Erfundene Vergangenheit | unbefristet |
| Stimmprofil | bis der Streamer es in der Weboberfläche löscht. Es gibt **keine automatischen Sicherungskopien**: Löschen entfernt es vom Rechner vollständig. Hat der Betreiber vorher ein [volles Backup](#das-volle-backup) erstellt, steht es dort noch darin, verschlüsselt |
| Eigene Stimme der Sprachausgabe | bis der Betreiber sie in der Weboberfläche löscht. Eine neue Aufnahme liegt bis zum Speichern nur im Arbeitsspeicher, höchstens 15 Minuten. Liegt die Stimme auch in einer Persona, bleibt sie dort, bis er sie herausnimmt oder die Persona löscht. Sie steckt außerdem in jedem [vollen Backup](#das-volle-backup), das er vor dem Löschen erstellt hat |
| Gelöschte und umbenannte Personen | unbefristet, ohne Namen. Von der Merkliste verschwindet ein Name, sobald alle Kopien bereinigt sind |
| Gespeicherter Prompt | wie die Betriebsprotokolle: feste Frist (Vorgabe 14 Tage), ältere Dateien werden beim Start gelöscht. Vor 0.7.0.00003-alpha blieb er liegen, bis der Betreiber ihn von Hand löschte |
| Kopien | die vorige Fassung bis zur nächsten Änderung, die tägliche Sicherung bis zur nächsten. Der Bestand von vor einem Wechsel der Ablage oder einem eingespielten Backup sieben Tage; die dabei ersetzten Einstellungen und Persona-Dateien der letzten drei Male |
| Betriebsprotokolle | feste Frist (Vorgabe 14 Tage), ältere Dateien werden beim Start gelöscht |
| Werte aus dem Stream | bis der Betreiber sie löscht oder ein neuer Wert sie ersetzt; mit einer Dauer versehen höchstens sieben Tage |
| WebUI-Konto | bis der Betreiber es löscht. Eine Sitzung verfällt 30 Tage nach ihrer letzten Nutzung; Abmelden oder ein neues Passwort beendet sie sofort. Der vorläufige Admin verschwindet, sobald das Konto angelegt ist. Die Adresse eines Geräts mit falschen Anmeldeversuchen bleibt eine Minute im Speicher, für die Sperre. Konto, Zertifikat und Zugangsschlüssel kann der Betreiber in eine mit Passwort verschlüsselte Datei exportieren; sie verlässt den Rechner nur, wenn er sie selbst weitergibt |
| Sperrliste der Weboberfläche | Fehlversuche je Netz eine Stunde im Speicher. Die erste Sperre (eine Minute) steht nur im Speicher, Wiederholungen in der Datenablage; die längste automatische Sperre dauert 7 Tage, 24 Stunden nach ihrem Ende ist der Eintrag gelöscht. Einträge von Hand bleiben, bis der Betreiber sie löscht oder ihre Dauer abläuft (dann ebenso 24 Stunden). Ohne Reverse Proxy gibt es keine Liste |
| Zugriffe beim Nachsehen nach Updates | auf dem Server des Betreibers **höchstens sieben Tage**: die Zugriffsprotokolle werden täglich gewechselt, sieben werden vorgehalten; Forgejo selbst schreibt einzelne Anfragen nicht mit. Was GitHub aufbewahrt, bestimmt GitHub (siehe [unten](#das-nachsehen-nach-updates)) |

Der **Wortlaut** eines Gesprächs bleibt damit nur befristet - was bleibt, ist
seine verdichtete Fassung im Tagebuch. Bis 0.6.5.15a stand hier, ältere
Einträge fielen einfach heraus; seither werden sie zusammengefasst, und die
Zusammenfassung geht mit jeder Anfrage an das Sprachmodell mit. Profile,
Tagebuch und erfundene Vergangenheit bleiben - das ist ihr Zweck, und es ist
der Punkt, an dem ein Betreiber eine bewusste Entscheidung treffen muss.

**Zur Größenordnung.** Im Wortlaut hält der Agent einen begrenzten Ausschnitt
vor, dazu im Archiv die zuletzt verdichteten Abschnitte - so viel, wie der
eingestellte Gesamtumfang fasst, mindestens für die Frist des Archivs. Zum
Vergleich: Die Streaming-Plattform selbst hält den vollständigen Chatverlauf
üblicherweise über Wochen vor. **Das Tagebuch dagegen reicht weiter zurück**
als beides - nicht im Wortlaut, aber als Zusammenfassung über die ganze
Betriebszeit.

Das ist keine Rechtfertigung - der Betreiber ist für seine eigene Verarbeitung
verantwortlich, unabhängig davon, was die Plattform tut, und beide sind
getrennte Verantwortliche mit getrennten Zwecken. Aber es ordnet die
Größenordnung ein, um die es hier geht.

### Betriebsprotokolle

Ein Dienst, der läuft, schreibt mit, was er tut. Diese Protokolle sind die
einzige Kategorie, die weder Zweck noch Nutzen im Gedächtnis des Agenten hat -
sie existieren für Fehlersuche und Nachvollziehbarkeit. Genau deshalb sind sie
der Ort, an dem personenbezogene Daten am ehesten unbemerkt liegen bleiben.

Drei Maßnahmen greifen dort:

| | |
| --- | --- |
| **Nicht schreiben** | Zeilen, die Chat-Nachrichten, Sprachtranskripte, Antworten oder Profildaten führen würden, sind an ihrer Entstehungsstelle als personenbezogen gekennzeichnet und werden verworfen, bevor sie in die Datei gelangen |
| **Pseudonymisieren** | Was übrig bleibt - vor allem Moderationsvorgänge, die aus Nachvollziehbarkeitsgründen dokumentiert bleiben sollen - trägt statt des Anzeigenamens eine gesalzene, stabile Kennung |
| **Befristen** | Ältere Dateien werden gelöscht. Die Voreinstellung orientiert sich an der Aufbewahrung der Streaming-Plattform; sie lässt sich verkürzen oder ganz abschalten |

Bemerkenswert an der ersten Maßnahme ist, dass sie **nicht** über Mustererkennung
läuft. Es wird nicht versucht, aus einer fertigen Logzeile herauszufiltern, was
darin nach einem Namen aussieht - sondern beim Schreiben der Zeile wird
entschieden, ob ihr Inhalt personenbezogen ist. Wer später eine neue Logmeldung
ergänzt, trifft diese Entscheidung an genau der Stelle, an der er den Inhalt
kennt. Dieselbe Überlegung wie beim Verzicht auf Filterlisten in der
[Sicherheit](sicherheit.md#struktur-statt-filter): eine Erkennung, die raten
muss, versagt still.

Nicht erfasst ist die Protokolldatei, die nur der Entwicklung dient - sie wird
bei jedem Start überschrieben und existiert damit ohnehin nur für die Dauer
einer Sitzung. Für einen von Hand gespeicherten Prompt gilt nur die Frist, nicht
die ersten beiden Maßnahmen: Er liegt im selben Ordner und enthält Gespräch und
Profilangaben im Wortlaut, bis er mit den Protokollen verfällt.

## Was die Maschine verlässt

Der Agent besteht aus vier Verarbeitungsstufen. Sie unterscheiden sich darin,
ob Daten das Gerät verlassen:

| Stufe | Wo sie läuft | Verlässt Daten die Maschine? |
| --- | --- | --- |
| **Spracherkennung** | frei konfigurierbar, **Vorgabe lokal** | **Kommt darauf an.** In der Vorgabe wird Audio auf der CPU in Text gewandelt und verlässt das Gerät nie. Stellt der Betreiber einen Cloud-Erkenner ein, geht der aufgenommene Ton dorthin |
| **Gedächtnispflege** | frei konfigurierbar, **Vorgabe lokal**, standardmäßig aus | **Kommt darauf an.** Sie muss vom Betreiber ausdrücklich eingeschaltet werden, und in der Vorgabe läuft sie auf dem Gerät. Stellt der Betreiber einen Endpunkt ein, geht dorthin, was die jeweilige Aufgabe braucht — bei der Faktenpflege die Äußerung und ein Auszug des Verlaufs, bei der Verdichtung **ein ganzer Sitzungsabschnitt** (siehe unten) |
| **Haupt-Sprachmodell** | frei konfigurierbar | **Kommt darauf an.** Zeigt die Konfiguration auf einen Cloud-Anbieter, gehen Daten dorthin. Zeigt sie auf ein selbst betriebenes Modell, nicht |
| **Sprachausgabe** | frei konfigurierbar | **Kommt darauf an.** Mit einem Cloud-Adapter geht der gesprochene Satz dorthin - und nur er. Mit einem lokalen Adapter wird auf der CPU vertont, und nichts verlässt das Gerät |

Für den Standardfall - ein Cloud-Anbieter für Sprachmodell und Sprachausgabe,
Erkennung lokal - heißt das: Audio bleibt lokal, Text geht raus.

**Die Spracherkennung hat diese Wahl erst seit dieser Version, und sie geht in
die unbequeme Richtung.** Bis hierher stand an dieser Stelle, aufgenommenes
Audio verlasse das Gerät nie - es gab schlicht keine andere Möglichkeit. Jetzt
gibt es eine: die Erkennung läuft, wie die Sprachausgabe, über eine
austauschbare Schicht, und einer der wählbaren Erkenner ist ein Cloud-Dienst.
Wer ihn einstellt, überträgt **den Ton selbst**, nicht nur abgeleiteten Text -
und damit die Stimme des Sprechenden und alles, was im Raum mitgesprochen wird.

Drei Dinge begrenzen das, und alle drei sind Bauart, nicht Versprechen:

- **Die Vorgabe bleibt lokal.** Wer nichts umstellt, ändert nichts.
- **Übertragen wird nur, was der Sprachaktivitätserkenner als Sprache erkannt
  hat**, und erst ab dem Beginn einer Äußerung. Ein Mikrofon, an dem niemand
  spricht, sendet nichts.
- **Das Weckwort wird immer lokal erkannt.** Die Schleife, die dauernd
  mithört, bekommt bauartbedingt einen Erkenner auf dem Gerät - auch dann,
  wenn für alles andere ein Cloud-Dienst eingestellt ist. Andernfalls ginge
  jede Sprachregung im Raum hinaus.

**Die Sprachausgabe muss aber nicht in die Cloud.** Sie läuft über eine
austauschbare Schicht, und es stehen lokale Stimmen zur Wahl, die auf der CPU
vertonen - ohne Konto und ohne Netzverbindung. Wer eine davon einstellt,
überträgt für die Sprachausgabe **gar nichts**. Das ist eine
Einstellung, kein anderer Programmstand.

Solange ein Cloud-Adapter eingestellt ist, gelten zwei Einschränkungen, die in
beide Richtungen gehen. Er bekommt **deutlich weniger** als das Sprachmodell:
keinen Gesprächsverlauf, kein Profil, keine Moderationsdaten - nur den einen
Satz, der gesprochen werden soll. Und er hängt ausschließlich am Sprachpfad;
Chat-Antworten werden nicht vorgelesen und erreichen ihn nie.

Trotzdem ist „keine personenbezogenen Daten" zu weit gegriffen. Der Sprachpfad
greift auf denselben Verlauf zu wie der Chat. Spricht der Agent über das
Geschehen im Chat, kann der gesprochene Satz Namen und Einzelheiten über Dritte
enthalten - und genau dieser Satz wird übertragen.

### Ein Sonderfall, der eigens genannt gehört

Seit 0.6.5.9a kann die Gedächtnispflege eine Aufgabe übernehmen, die sich von
den übrigen unterscheidet: sie formt den **Anfang der Antwort**, während der
Sprecher noch spricht. Dafür liest sie den wachsenden Zwischenstand der
Erkennung mit — mehrfach je Äußerung, nicht einmal danach.

Läuft sie lokal, bleibt das auf dem Gerät wie alles andere. Zeigt der Betreiber
sie auf einen Endpunkt, ist der Unterschied zu den übrigen Stufen jedoch
wesentlich: es gehen **Bruchstücke aus dem laufenden Sprechen** hinaus, nicht
die fertige Äußerung. Wer eine Vertraulichkeitsabwägung trifft, sollte das
getrennt bewerten.

**Die Vorgabe ist aus.** Die Funktion muss ausdrücklich eingeschaltet werden,
und sie setzt eine eingeschaltete Gedächtnispflege voraus. Welcher Endpunkt
gilt, lässt sich je Aufgabe getrennt einstellen — eine Aufgabe darf lokal
bleiben, während eine andere über einen Dienst läuft.

Die Statusanzeige der Software führt dafür eine eigene Farbe: **blau heißt,
dass kein Dritter die Inhalte sieht.** Maßgeblich ist dabei der Zugriff, nicht
der Besitz — ein gemieteter Server in einem Rechenzentrum gilt als nicht
vertraulich, weil der Betreiber an die Daten kommt.

### Weitere Aufgaben, die je Endpunkt getrennt schaltbar sind

Die Gedächtnispflege ist inzwischen keine einzelne Tätigkeit mehr, sondern ein
Bündel. Diese Aufgaben senden anderes als die Faktenpflege, und wer eine
Vertraulichkeitsabwägung trifft, sollte sie einzeln ansehen:

| Aufgabe | Was hinausgeht, wenn sie auf einem Endpunkt läuft | Vorgabe |
| --- | --- | --- |
| **Verdichtung des Verlaufs** | ein **ganzer Sitzungsabschnitt** statt einer einzelnen Äußerung — in Stücken, damit er in das Kontextfenster passt. Das ist die größte Menge, die an dieser Stelle je übertragen wurde | an, sobald die Gedächtnispflege läuft |
| **Anfang der Antwort** | zusätzlich zum Zwischenstand der Erkennung auch **die Beschreibung der Figur selbst** — Persönlichkeit, Sprechweise, Regeln. Rund 6400 Wortbestandteile je Aufruf | aus |
| **Erfundene Vergangenheit** | eine **Anekdote, die der Agent selbst erfunden und als solche ausgezeichnet hat** - aus der Hintergrundgeschichte der Persona. Als Person kommt darin in der Regel nur der Streamer vor | aus |
| **Erledigt-Prüfung** | nach **jeder Antwort**, solange im jüngsten Tagebucheintrag etwas offen ist: die offenen Punkte und der letzte Wortwechsel - die Nachricht samt Absender und die Antwort darauf | an, sobald die Gedächtnispflege läuft |
| **Unterbrechen** | während der Agent spricht und jemand dazwischenredet: das Gesagte des Agenten, der Zwischenstand der Erkennung und ein Auszug des Verlaufs | aus |
| **Erinnerung aus dem Archiv** | bei **jeder Anfrage** die Nachricht (in Voice schon der Zwischenstand der Erkennung) und das Verzeichnis des Archivs - Zeiten, Themen, Beteiligte. Bezieht sich die Frage auf früher, dazu **Auszüge aus dem archivierten Wortlaut**, bei einer Frage im [privaten Gespräch](#das-private-gespräch-des-betreibers) auch aus dem Verlauf, der noch nicht im Archiv liegt | aus |
| **Prüfung einer Persona** | der **Text der Persona**, wenn der Betreiber sie einliest, weitergibt oder freigibt - auch der einer fremden. Zuschauerdaten sind nicht dabei | nur auf der Seite Persona |

**Die Erinnerung liest den Wortlaut, das Haupt-Sprachmodell nicht.** Seit
0.6.7.01386-alpha kann die Gedächtnispflege im Archiv nachsehen, wenn jemand
nach Früherem fragt. Die Auszüge liest dabei nur sie; an das
Haupt-Sprachmodell geht eine kurze Zusammenfassung, für diese eine Antwort,
und sie wird nicht in den Verlauf geschrieben. Läuft die Gedächtnispflege auf
einem Endpunkt, sieht dessen Betreiber die Auszüge im Wortlaut.

**Die Figurenbeschreibung ist keine Personendatei**, und sie steht hier trotzdem:
sie ist der einzige Teil, den der Betreiber selbst geschrieben hat und über den
er womöglich nicht nachdenkt, wenn er einen Endpunkt einstellt. Was darin an
Dritten erwähnt wird, geht mit hinaus.

**Die erfundene Vergangenheit betrifft die Figur, nicht das Publikum.** Sie ist
die Hintergrundgeschichte der Persona - Herkunft, Erlebnisse, Eigenheiten -,
und der einzige Mensch, der darin regelmäßig vorkommt, ist der Streamer: er
steht im Systemprompt als ihr Gegenüber. Sie entsteht allerdings im Gespräch,
und ein Zuschauer ist darin nicht ausgeschlossen. Der Agent hält sie fest,
damit er sich beim nächsten Mal nicht widerspricht; dieselbe Datei kann also
über Wochen wachsen.

### Die Vorentscheidung im Chat

Seit 0.6.6.40000-alpha steht vor dem Haupt-Sprachmodell eine kleine
Vorentscheidung: Soll der Agent auf eine Chatnachricht überhaupt antworten?
Dafür gehen **die Chat-Regeln der Persona, die letzten 15 Einträge des Verlaufs
und die neue Nachricht** hinaus - an dasselbe Sprachmodell wie die Antwort, oder
an einen eigenen Endpunkt, wenn der Betreiber einen einstellt.

Sie ist **immer aktiv** und läuft in der Vorgabe über das Haupt-Sprachmodell.
Damit kommt kein neuer Empfänger hinzu: was dorthin geht, ist ein Ausschnitt
dessen, was die Antwort ohnehin bekäme. Ein **eigener Endpunkt** dagegen ist
ein weiterer Anbieter mit eigenem Ausschnitt - wer einen einstellt, sollte ihn
in der Auftragsverarbeitung mitzählen.

Sie **entfällt**, wenn jemand den Agenten direkt anspricht: Dann geht die Nachricht
gleich mit dem vollen Kontext an das Haupt-Sprachmodell.
Seit 0.8.0.01322-alpha gilt das auch für Stichwörter, die der Betreiber in der
Erweiterung Streaming hinterlegt, etwa „discord“, je Eintrag höchstens einmal in
der Minute. Der hinterlegte Text geht für diese eine Antwort mit, neue Empfänger
kommen nicht hinzu.

### Wenn der Agent von sich aus spricht

Seit 0.6.7.00117-alpha kann der Agent eine Stille im Chat von sich aus brechen.
Das ist **standardmäßig aus**; der Betreiber schaltet es ein und wählt, ob die
Antwort im Chat, über die Stimme oder in beiden erscheint. Es läuft **nur
während des Streams**.

Neu daran ist, dass etwas hinausgeht, **ohne dass jemand geschrieben hat**.
Ist es eine Zeit lang still, bekommt die
[Vorentscheidung](#die-vorentscheidung-im-chat) statt einer Chatnachricht eine
feste Systemnachricht ("es ist eine Weile still") - dazu wie sonst die
Chat-Regeln der Persona und die letzten 15 Einträge des Verlaufs. Entscheidet
sie zu sprechen, geht dieselbe Nachricht mit dem vollen Kontext an das
Haupt-Sprachmodell, wie bei einer Chatnachricht. Neue Empfänger kommen nicht
hinzu, und gespeichert wird nur die Antwort des Agenten, wie jede andere. In der
Vorgabe schweigt er nach zwei Meldungen ohne Antwort, bis wieder jemand schreibt.

### Das private Gespräch des Betreibers

Seit 0.7.0.00266-alpha kann der Betreiber mit dem Agenten unter vier Augen
schreiben, seit 0.7.0.00367-alpha auch sprechen. Für die Zuschauer zählt dabei,
in welche Richtung etwas fließt:

- **Aus dem öffentlichen Gespräch wird gelesen.** Damit der Agent weiß, wovon die
  Rede ist, bekommt er das Tagebuch, die letzten 20 Zeilen des öffentlichen Chats
  und, was die Erinnerung heraussucht, dazu Profile und Gemeinschaftswissen. Was
  der Betreiber dort über jemanden bespricht, kann also auf dessen Nachrichten
  aufbauen und steht danach im privaten Verlauf.
- **Zurück fließt nur die Stimmung.** Der öffentliche Agent erfährt nichts aus dem
  privaten Gespräch, bis auf seinen eigenen Zustand, je Wert höchstens ein
  einzelnes Wort. Profile, Einstufungen und Gemeinschaftswissen ändern sich
  dadurch nicht, Moderationsbefehle werden dort nicht ausgeführt, und an die
  Chat-Plattform geht nichts.
- **An die Anbieter geht es wie jedes andere Gespräch.** Laufen Sprachmodell,
  Gedächtnispflege, Erkennung oder Stimme als Dienst, bekommen sie, was sie für
  ihre Aufgabe brauchen. „Privat“ heißt getrennt vom Stream, nicht getrennt vom
  Anbieter.
- **Sehen kann es jeder, der an der Weboberfläche angemeldet ist.** Eigene Konten
  je Person gibt es nicht. In den Betriebsprotokollen und in der Anzeige der
  letzten Anfrage steht nichts daraus.

Während eines Streams geht alles Gesprochene an das öffentliche Gespräch; privat
schreiben kann der Betreiber auch dann. Vom Beginn des Streams weiß Remi AI
allerdings nur, wenn die Chat-Anbindung ihn meldet. **Ein Widerspruch erreicht das
private Gespräch nicht**, siehe
[unten](#verlauf-tagebuch-und-erfundene-vergangenheit-bleiben-unberührt).

### Die Stimmprüfung bleibt auf dem Gerät

Seit 0.6.6.50000-alpha kann der Agent die Stimme des Streamers kennenlernen.
Der Streamer spricht dafür beim Einrichten sechs kurze Aufnahmen; daraus
entsteht das **Stimmprofil** - Zahlenreihen, keine Aufnahmen. Danach wird jede
Äußerung, die das Mikrofon aufnimmt, mit diesem Profil verglichen. Der Betreiber
wählt, was daraus folgt: In der Stufe *messen* steht das Ergebnis nur als
Prozentwert im Betriebsprotokoll und in der Weboberfläche. In der Stufe *scharf*
wird eine Aufnahme, die lang genug für ein Urteil ist und nicht passt,
**verworfen, bevor sie das Sprachmodell erreicht**.

Drei Dinge gelten dabei, und alle drei sind Bauart:

- **Nichts davon verlässt das Gerät.** Das Modell, das die Stimme beschreibt,
  wird einmal heruntergeladen und rechnet danach auf der CPU. Es gibt keinen
  Cloud-Weg für diese Prüfung - auch dann nicht, wenn für die Erkennung ein
  Cloud-Dienst eingestellt ist.
- **Geprüft wird jede Stimme, festgehalten nur eine.** Auch eine fremde Stimme
  im Raum wird mit dem Profil verglichen, sonst könnte die Prüfung sie nicht
  erkennen. Für sie entsteht aber nichts: kein Profil, keine Zahlenreihe, nur
  eine Zeile mit dem Prozentwert im Protokoll, ohne Namen und ohne Inhalt.
- **Das Profil gehört dem Streamer und ist abschaltbar.** Die Funktion ist in
  der Vorgabe aus, das Profil entsteht nur, wenn er es selbst einrichtet, und
  „Löschen“ entfernt es, ohne dass Remi AI eine Kopie behält.

Im Betrieb mit [Server und Client](#server-und-client) liegt das Profil beim
Client und wird dort geprüft. Der Server erfährt nur das Ergebnis und, seit
0.7.0.00053-alpha, den Prozentwert dazu, damit die Weboberfläche ihn zeigen kann.
Profil, Zahlenreihen und Aufnahme schickt der Client dafür nicht.

Der Widerspruchsweg der Zuschauer berührt das Profil nicht - es enthält keine
Zuschauerdaten.

Nach dem Einrichten zeigt eine **Gegenprobe**, wie gut das Profil trennt: Der
Agent vergleicht es mit Sätzen in seiner eigenen Stimme und mit 20 fremden
Stimmen. Dafür entstehen zwei lokale Bestände - die **Tonablage** mit den
einmal erzeugten Sätzen (ist die Stimme des Agenten der Klon einer echten
Person, ist es deren Stimme) und die **Gegenprobe** mit den Zahlenreihen der
fremden Stimmen. Diese stammen aus LibriSpeech, einem offenen Hörbuchkorpus
unter CC BY 4.0; abgeholt wird beim Einrichten **einmal** über Hugging Face,
der Ton wird verworfen, nur die Zahlen bleiben. Die Datensatzkarte verlangt,
die Sprecher nicht zu identifizieren - die Gegenprobe fragt nur, ob jemand
**nicht** der Streamer ist. Ist die Sprachausgabe ein Cloud-Dienst, gehen
außerdem **einmal** drei feste Sätze dorthin, nach Rückfrage.

### Die Weboberfläche auf anderen Geräten

Seit 0.6.8.01331 lässt sich die Weboberfläche auch von einem anderen Gerät im
Heimnetz öffnen, **nur mit Anmeldung** und über HTTPS (oder über einen
Reverse-Proxy des Betreibers). Wer angemeldet ist, sieht dasselbe wie am
Rechner selbst: Chattexte, auch die des privaten Gesprächs, was der Agent hört
und spricht, den Atlas mit
Zuschauerprofilen und Moderationsgründen, die Einstellungen. Diese Daten
verlassen damit den Rechner - aber nur zu einem Gerät, das der Betreiber mit
seinem eigenen Konto angemeldet hat. Auf dem Rechner selbst geht die
Oberfläche weiter ohne Passwort; was dort von außen über einen Tunnel oder
Proxy kommt, zählt nicht als lokal. Ein Konto für mehrere Personen gibt es
nicht.

Über einen Reverse-Proxy mit eigener Domain ist die Oberfläche auch **aus dem
Internet** erreichbar. Dann greift die Sperrliste aus der
[Tabelle oben](#was-gespeichert-wird). Sperrt der Betreiber ganze Länder, schlägt
Remi AI die Adresse eines Besuchers **nur auf dem eigenen Rechner** nach, in einer
heruntergeladenen Länderdatenbank; an einen Dienst geht sie dafür nicht.

**Schlüssel bleiben auf dem Rechner.** Zugangsschlüssel und Passwörter zeigt die
Oberfläche nicht an. Ausgenommen sind die zwei Schlüssel, die Remi AI selbst
vergibt oder prüft - der für die eigene Schnittstelle und der für den Client:
Sie gehen auf den Klick „Kopieren“ in die Zwischenablage des angemeldeten
Geräts. Ein Schlüssel gehört außerdem zu seinem Dienst: Trägt jemand in der
Oberfläche eine andere Adresse ein, verwirft Remi AI den gespeicherten Schlüssel, statt
ihn dorthin zu schicken. Der Schlüssel für Hugging Face geht nur an Hugging Face
(seit 0.7.0.00714-alpha).

### Server und Client

Seit 0.6.8 kann Remi AI als **Server ohne Bildschirm** laufen, mit einem Client am
Arbeitsplatz oder nur über den Browser. Gedächtnis, Profile und Protokolle liegen
dann auf dem Server. Zwischen beiden geht verschlüsselt hin und her:

| Weg | Was |
| --- | --- |
| Client → Server | der erkannte Text einer Äußerung, auch die Zwischenstände, dazu das Ergebnis der Stimmprüfung mit Prozentwert und ob Erkennung und Stimme bereit sind. **Der aufgenommene Ton bleibt beim Client.** Einzige Ausnahme: Nimmt der Betreiber dort eine [eigene Stimme](#stimmen-und-personas-weitergeben) auf und speichert sie, geht diese Aufnahme an den Server, denn der spricht damit |
| Browser → Server | Spricht der Betreiber im Browser, geht dagegen **der Ton des Mikrofons** an den Server und wird dort erkannt. Gespeichert wird er nicht, nur der erkannte Text wie bei jeder Runde |
| Server → Client oder Browser | der Ton der Antwort, die Weboberfläche und die Konsolenausgabe des Servers. Für das Stimmprofil am Client dazu die Zahlenreihen der Gegenprobe |

Das Mikrofon im Browser öffnet sich erst nach einem Klick und mit der Freigabe
des Browsers. Es bleibt dann offen, bis die Seite geschlossen wird. Eine
[Stimmprüfung](#die-stimmprüfung-bleibt-auf-dem-gerät) gibt es auf diesem Weg
nicht: Erkannt wird, wer am Mikrofon spricht.

**Wo der Server steht, entscheidet mit.** Im eigenen Haus sieht kein Dritter die
Daten. Auf einem gemieteten Server liegt alles aus der Tabelle „Was gespeichert
wird“ beim Hoster, auch wenn alle vier Stufen dort lokal laufen. Er gehört dann
in die Auftragsverarbeitung.

**Die Chat-Anbindung darf auf einem dritten Rechner laufen.** Seit 0.8.0.01115-alpha
nimmt der Server sie auch über das Heimnetz an, nur verschlüsselt und mit Schlüssel. Hin gehen
Chatnachrichten mit Anzeigenamen, Befehle und Ereignisse, zurück die Antworten und
Aktionen, siehe [Datensparsamkeit](#datensparsamkeit-im-entwurf).

### Das volle Backup

Seit 0.6.8.03364-alpha kann der Betreiber alles, was sich nicht neu laden lässt,
in eine Datei schreiben: Einstellungen, Zugangsdaten, Persona und das ganze
Gedächtnis - Profile, Verlauf, Tagebuch, Archive, das private Gespräch,
Moderationsvorgänge,
Sperrliste, eigene Stimmen und das Stimmprofil, also auch **biometrische Daten**.

- **Verschlüsselt:** AES-256-GCM, der Schlüssel entsteht aus einem Passwort, das
  der Betreiber wählt. Ohne Passwort ist nicht einmal zu sehen, was darin steht.
- **Nur am eigenen Rechner oder im gekoppelten Remi-Fenster:** Im Browser lässt
  sich kein Backup erstellen. Eine gestohlene Anmeldung zöge sonst alles auf
  einmal ab.
- **Remi AI verschickt es nicht.** Wohin die Datei kommt, entscheidet der
  Betreiber, und er löscht sie auch: Ein Widerspruch erreicht sie nicht.
- **Beim Einspielen gelten Widersprüche und Löschungen weiter**, die seit dem
  Backup dazukamen. **Das gilt nur auf demselben Rechner:** Ein frisch
  aufgesetzter weiß davon nichts. Dort muss der Betreiber sie selbst nachholen.

### Stimmen und Personas weitergeben

Seit 0.7.0.00820-alpha steckt eine eigene Stimme samt Wortlaut in einer Datei
(`.remivoice`), seit 0.7.0.00923-alpha auch die ganze Persona (`.remipersona`).
Beide sind dafür gedacht, an andere weitergegeben zu werden. **Die Dateien sind
verpackt, nicht geheim:** Jede Installation von Remi AI kann sie ohne Passwort
öffnen. Remi AI verschickt sie nicht; wohin sie kommen, entscheidet der Betreiber.

- **Die Stimme eines Menschen** trägt in der Datei den Vermerk „nur benutzen“.
  Remi AI spricht damit, nimmt sie aber nicht als Vorlage für neue Stimmen. Der
  Vermerk reist mit, und fehlt er, gilt er als gesetzt. Aufnehmen lässt sie sich nur
  am Rechner mit Remi AI oder am Client, nicht in einem Browser auf einem anderen
  Gerät, und erst nach der Bestätigung, dass die Erlaubnis vorliegt. Der Vermerk
  bindet Remi AI, keine anderen Programme: Wer die Datei hat, hat die Aufnahme.
- **Eine Persona kann eine solche Stimme enthalten.** Ist es die eines Menschen, ist
  sie bei der Weitergabe nicht vorausgewählt.
- **Angaben über den Betreiber gehen nie mit** - weder seine Beschreibung noch seine
  Pronomen, und beim Einlesen einer fremden Persona werden sie ebenso verworfen.
  **Eine Lücke bleibt:** Steht sein Name wörtlich im Text der Persona statt als
  Platzhalter, geht er mit. Zuschauerdaten stehen in einer Persona nur, wenn der
  Betreiber sie selbst hineinschreibt.
- **Vor dem Einlesen und Weitergeben wird der Text geprüft**, auch von einem
  Sprachmodell. In der Vorgabe liest die Gedächtnispflege; läuft sie auf einem
  Endpunkt, sieht dessen Betreiber den Text. Das Haupt-Sprachmodell springt nur ein,
  wenn es auf dem eigenen Rechner läuft. Bei einem Anbieter liest es nur, wenn der
  Betreiber das ausdrücklich so einstellt.

Was eine fremde Persona auslösen kann und was nicht, steht auf der
[Sicherheitsseite](sicherheit.md#personas-aus-fremder-hand).

### Vollständig lokaler Betrieb

Seit dieser Version lassen sich **alle vier Stufen auf dem Gerät betreiben**:

| Stufe | Lokal? |
| --- | --- |
| Spracherkennung | **wählbar** - die Vorgabe ist lokal, und das Weckwort wird immer lokal erkannt |
| Gedächtnispflege | **wählbar** - die Vorgabe ist lokal, und standardmäßig läuft sie gar nicht |
| Sprachausgabe | **wählbar** - lokale Stimmen stehen zur Verfügung |
| Haupt-Sprachmodell | **wählbar** - die Schnittstelle ist ein offener Standard, jedes selbst betriebene Modell mit dieser Schnittstelle genügt |

Damit ist „nichts verlässt das Gerät" keine theoretische Randstellung der
Skala mehr, sondern eine Konfiguration, die man tatsächlich einstellen kann.
Bis zur vorigen Version war sie unerreichbar: der gesprochene Satz musste immer
hinaus.

Bei der Spracherkennung ist „wählbar" allerdings anders gemeint als bei den
übrigen drei Zeilen. Dort ist die Vorgabe ein Cloud-Dienst und lokal die
Alternative; hier ist es umgekehrt. Die Zeile steht in der Tabelle, weil das
Papier auch die Wege benennen muss, die **aus** dem lokalen Betrieb
herausführen - nicht nur die hinein.

Drei Einschränkungen, damit die Aussage trägt:

- **Modelle müssen einmal geladen werden.** Erkennung, Sprachausgabe und ein
  lokales Sprachmodell brauchen bei der Einrichtung eine Internetverbindung.
  Dabei gehen **keine Nutzerdaten** hinaus - es wird nur heruntergeladen. Im
  Betrieb danach ist keine Verbindung nötig.
- **Das Nachsehen nach Updates geht trotzdem hinaus.** Seit 0.6.7 fragt
  Remi AI stündlich nach einem neuen Stand und einmal am Tag nach einer Liste
  für die Modellprüfung - ohne Nutzerdaten, aber mit IP-Adresse und Uhrzeit
  (siehe [unten](#das-nachsehen-nach-updates)).
- **Der Client ist eine eigene Frage.** Der Server hat keine Plattform-Anbindung
  (siehe [Datensparsamkeit](#datensparsamkeit-im-entwurf)); die Verbindung zu
  Twitch, YouTube oder Discord besteht beim Frontend. „Lokal" bezieht sich auf
  die Verarbeitung im Agenten, nicht auf die Chat-Plattform dahinter.

### Das Nachsehen nach Updates

Seit 0.6.7 aktualisiert sich Remi AI aus dem eigenen Release. Dafür sieht es
beim Start und danach **stündlich** nach, ob es einen neuen Stand gibt.
Geladen wird erst, wenn der Betreiber es bestätigt, eingespielt beim nächsten
Start. Das ist eine Verbindung nach außen, die es vorher nicht gab - auch im
sonst vollständig lokalen Betrieb.

- **Was hinausgeht:** eine Anfrage nach dem Release des eingestellten Kanals
  (`stable` oder `nightly`) und, nach Bestätigung, der Download. **Keine
  Nutzerdaten**: kein Verlauf, kein Profil, keine Konfiguration, keine
  Kennung der Installation.
- **Wer es sieht:** GitHub, wo das Release liegt. Wie bei jedem Abruf sieht
  der Anbieter die **IP-Adresse und die Uhrzeit**. Während der geschlossenen
  Testphase geht ein Lese-Token mit. Er gehört zum Konto des Betreibers und
  ist für alle Tester derselbe: er weist den Abruf als berechtigt aus, nicht
  die Person.
- **Die zweite Quelle:** Antwortet GitHub nicht, fragt Remi AI ein Forgejo
  des Betreibers auf dessen Server in Deutschland - nur, wenn dafür eine
  eigene Zugangsdatei vorliegt. Dort fallen dieselben Angaben an, und sie
  landen **beim Betreiber selbst**: IP-Adresse, Uhrzeit und die abgerufene
  Datei in den Zugriffsprotokollen des Servers. Sie werden täglich gewechselt
  und **höchstens sieben Tage** vorgehalten; Forgejo selbst schreibt einzelne
  Anfragen nicht mit. Auch hier ist der Lese-Token für alle derselbe; eigene
  Konten für Tester gibt es nicht.
- **Abschalten lässt sich das Nachsehen derzeit nicht.** Ohne Lese-Token geht
  die Anfrage trotzdem hinaus, findet während der Testphase aber nichts. In
  einem Entwicklerklon erscheint nur ein Hinweis, geladen wird dort nichts -
  nachgesehen wird trotzdem.

**Seit 0.8.0.01115-alpha gilt dasselbe für die Erweiterungen.** Im selben Takt holt Remi AI ein
Verzeichnis ihrer neuesten Fassungen, von denselben zwei Quellen, mit demselben Lese-Token und
denselben Angaben. Auch hier wird erst auf Knopfdruck geladen. Welche Erweiterungen installiert
oder eingeschaltet sind, geht nicht hinaus; wer eine lädt, ist an der abgerufenen Datei zu
erkennen.

Eine frische Installation über den Runner (`run.bat`) lädt das Release
ebenfalls von GitHub, mit denselben Angaben - einmal, bei der Einrichtung.

**Zwei weitere Abrufe** laufen im Betrieb, beide aus einem öffentlichen
Repository des Projekts auf GitHub, ohne Lese-Token und ohne Nutzerdaten. Auch
hier sieht GitHub IP-Adresse und Uhrzeit:

- **Einmal am Tag** die Sperrliste der Modellprüfung: bekannte schädliche
  Modelldateien, gegen die Remi AI Modelle auf dem Rechner prüft. Abschalten
  lässt sich das derzeit nicht.
- **Höchstens einmal pro Woche** die Länderdatenbank - nur, wenn der Betreiber
  Länder sperrt und dem ersten Download zugestimmt hat.

**Bilder fremder Anbieter laden direkt im Browser.** Seit 0.8.0.01526-alpha gibt es dafür einen
Schalter, der ab Werk aus ist. Schaltet der Betreiber ihn ein, lädt jedes Gerät, das den Chat der
Weboberfläche zeigt, Emotes anderer Kanäle und GIFs selbst beim Anbieter, etwa Twitch, 7TV oder
Giphy. Der Anbieter sieht die IP-Adresse dieses Geräts, die Uhrzeit und das abgerufene Bild, aber
weder den Chat noch die Adresse der Oberfläche. Erlaubt sind nur Anbieter, die eine Erweiterung
angemeldet hat, und nur über HTTPS. Die Bildadressen hält Remi AI nur im Arbeitsspeicher.
Zuschauer betrifft das nicht, sie sehen diese Oberfläche nicht.

### Und der Gegenpol: vollständig fremder Betrieb

Dieselbe Wahlfreiheit gilt in die andere Richtung. Wer alle vier Stufen auf
Dienste stellt, betreibt den Agenten vollständig fremd — und das ist keine
theoretische Randstellung, sondern für manche der naheliegende Aufbau: ein
Rechner ohne Grafikkarte, alles über Endpunkte.

Dann verlässt **praktisch alles** das Gerät, und zwar mehr, als die Summe der
Einzelzeilen vermuten lässt:

- **der aufgenommene Ton** an den Erkenner — nicht abgeleiteter Text, sondern
  die Stimme selbst und alles, was im Raum mitgesprochen wurde
- **der gesamte Gesprächsverlauf** mit jedem Zug an das Sprachmodell
- **der gesprochene Satz** an die Sprachausgabe
- **Abschnitte, Figurenbeschreibung und erfundene Vergangenheit** an die
  Gedächtnispflege, je nachdem welche ihrer Aufgaben eingeschaltet sind

Das kann an **vier verschiedene Anbieter** gehen. Jeder sieht einen anderen
Ausschnitt, keiner das Ganze — aber jeder sieht genug, um Personen
wiederzuerkennen.

**Eines bleibt bauartbedingt lokal, auch in dieser Einstellung: das Weckwort.**
Die Schleife, die dauernd mithört, bekommt immer einen Erkenner auf dem Gerät.
Andernfalls ginge jede Sprachregung im Raum hinaus, auch die, die niemandem
galt. „Vollständig fremd" heißt also: alles, was der Agent verarbeitet — nicht
alles, was das Mikrofon hört.

**Zwischen den beiden Polen liegt der Normalfall.** Die vier Stufen sind
einzeln einstellbar, und die Gedächtnispflege noch einmal je Aufgabe. Die
üblichen Aufbauten mischen: Erkennung lokal, Sprachmodell und Stimme über
Dienste, Gedächtnispflege aus. Das Papier nennt die Pole, weil sie die Grenzen
des Möglichen abstecken — nicht, weil jemand sie einstellen müsste.

## Was in den Prompt geht

Das ist die wichtigste Aussage dieser Seite, und sie wird oft übersehen: **An
das Haupt-Sprachmodell geht nicht nur die aktuelle Nachricht.**

Vor jeder Anfrage stellt der Server einen Kontext zusammen. Darin stehen unter
anderem:

- der jüngste Gesprächsverlauf, also auch Beiträge anderer Personen
- das Profil der sprechenden Person samt gespeicherter Merkmale
- das Profil einer zweiten Person, wenn sie in der Nachricht erwähnt wird
- ob für diese Person eine Moderationsstufe aktiv ist
- ob sie im Kanal Mod oder VIP ist, und was eine laufende Umfrage oder Vorhersage gerade zeigt (seit 0.8.0.01738-alpha)
- Zustandsdaten des Streams und der Persona, auch eigene Werte, wenn der Betreiber sie in der
  Persona verwendet

Wer also einen Cloud-Anbieter für das Sprachmodell nutzt, überträgt damit die
gespeicherten Zuschauerdaten an diesen Anbieter - nicht als Datenbank-Export,
aber laufend und in Ausschnitten. Das ist keine Nebenwirkung, sondern der
Mechanismus, durch den der Agent sich überhaupt an Leute erinnert.

**Der Betreiber kann es nachlesen.** Die Weboberfläche zeigt die letzte Anfrage
im Wortlaut, je eine aus Sprache und Chat, gehalten nur im Arbeitsspeicher; das
private Gespräch zeigt sie dort nicht. Erst
wenn er sie speichert, entsteht eine Datei - mit allem, was oben steht.

Wer das nicht möchte, kann das Sprachmodell auf einen selbst betriebenen
Endpunkt zeigen. Zusammen mit einer lokalen Stimme und der lokalen Erkennung -
der Vorgabe - verlässt dann **nichts mehr** die Maschine: Erkennung, Modell und
Sprachausgabe laufen alle auf dem Gerät.
Bis dahin blieb der Satz für die Sprachausgabe als einziger Abfluss übrig; er
ist es nicht mehr. Die Steuerungsebene ist bewusst so entworfen, dass sie auch
mit kleinen lokalen Modellen funktioniert - siehe
[Modell-Portabilität](technik.md#modell-portabilität-und-tempo).

### Vier Abstufungen

Zwischen „alles beim Anbieter" und „nichts verlässt das Gerät" liegen zwei
mittlere Stufen; die zweite dürfte in der Praxis die häufigste sein. Die
unterste ist seit der lokalen Sprachausgabe **wörtlich** zu nehmen:

| Aufbau | Wohin Zuschauerdaten gehen |
| --- | --- |
| Sprachmodell bei einem Endkunden-Anbieter | An den Anbieter, zu dessen Bedingungen - die Aufbewahrung und eine mögliche Verwendung zum Training richten sich nach dem Tarif |
| Sprachmodell über einen Geschäftszugang mit Auftragsverarbeitungsvertrag, ohne Protokollierung und ohne Trainingsfreigabe | An den Anbieter, aber als weisungsgebundener Auftragsverarbeiter |
| Sprachmodell selbst betrieben, Sprachausgabe in der Cloud | Nirgendwohin - bis auf den gesprochenen Satz |
| Sprachmodell selbst betrieben, Sprachausgabe lokal | **Nirgendwohin.** Nichts verlässt das Gerät |

Die Tabelle setzt die Erkennung in ihrer Vorgabe voraus, also lokal. Wird
stattdessen ein Cloud-Erkenner eingestellt, verschiebt das **jede** Zeile: dann
geht Ton hinaus, und zwar unabhängig davon, wo Sprachmodell und Sprachausgabe
laufen. Die unterste Zeile gilt dann nicht mehr.

Die mittlere Stufe ist der Punkt, an dem sich die Frage nach der
Auftragsverarbeitung sauber lösen lässt, statt sie zu umgehen: Vertrag,
Zweckbindung, keine Weiterverwendung. Die untere Stufe lässt sie ganz entfallen.
Die Wahl liegt beim Betreiber, und sie ist eine Konfigurationsfrage - kein
anderer Programmstand.

## Widerspruch

Betroffene können der Speicherung ihrer personenbezogenen Daten über einen
Chat-Befehl widersprechen. Der Befehl läuft deterministisch im Server und geht
gar nicht erst durch das Sprachmodell.

**Er kommt allerdings vom Frontend, nicht vom Server.** Der Server erkennt ihn
als eigene Befehlsart, strikt getrennt von allem, was das Sprachmodell erzeugt -
gesendet werden muss er aber von der Anbindung an die Chat-Plattform. Die
mitgelieferte tut das. Wer eine eigene baut, muss den Befehl weiterreichen,
sonst läuft der Widerspruchsweg ins Leere, während dieses Papier ihn zusagt.

**Er hängt an der Erweiterung „Streaming“.** Schaltet der Betreiber sie aus, kann sich niemand mehr
abmelden: Wer es versucht, bekommt eine Absage, und die Oberfläche weist den Betreiber darauf
hin. Schon eingelegte Widersprüche gelten weiter.

Er **leert und sperrt** die betroffenen Felder. Das Sperren ist dabei der
wichtigere Teil: Ein bloßes Löschen würde bedeuten, dass die Gedächtnispflege
dieselben Angaben beim nächsten Gespräch erneut sammelt. Ein gesperrtes Feld
kann nicht wieder befüllt werden, auch nicht vom Modell. Aufheben kann die
Sperre nur der Betreiber, in der Weboberfläche, je Feld und nach Rückfrage; von
selbst fällt sie nie.

**Er gilt auch für die Kopien, die Remi AI selbst anlegt.** Die Sicherung wird
gleich neu geschrieben, ein alter Bestand von vor einem Wechsel der Ablage
gelöscht, ebenso beschädigte Profildateien und Datenbanken, die Remi AI
beiseitegelegt hat (seit 0.7.0.00597-alpha). Geht das gerade nicht, holt Remi AI es nach, spätestens beim nächsten
Start mit Zugriff auf die Daten. **Nicht erreicht** werden Kopien, die der
Betreiber selbst angelegt hat, volle Backups
und die Sicherungen und Protokolle eines eigenen Datenbankservers.

**Was dabei erhalten bleibt, und warum.** Der Widerspruch ist nicht vollständig.
Das ist die wichtigste Einschränkung dieser Seite, deshalb hier vollständig
aufgeschlüsselt:

| Feld | Beim Widerspruch |
| --- | --- |
| Geburtstag | geleert und gesperrt |
| Gesammelte Merkmale | geleert und gesperrt |
| Freitextfeld | geleert und gesperrt |
| Anzeigename | **bleibt** |
| Bevorzugte Anrede | **bleibt** |
| Hinterlegtes Geschlecht | **bleibt** |
| Gewünschte Sprache der Anrede | **bleibt** |
| Einstufung durch den Agenten | **bleibt** |
| Zeitpunkt des ersten Auftretens | **bleibt** |
| Zeitpunkt der letzten Nachricht | **bleibt** |
| Zeitpunkt der letzten Begrüßung | **bleibt** |
| Vermerk der letzten Geburtstagsgratulation | geleert |

Die Trennlinie folgt einem Prinzip: Geleert wird, was der Agent über eine Person
*angesammelt* hat. Erhalten bleibt, was der Betrieb braucht, um überhaupt noch
richtig zu funktionieren - Anzeigename, Anrede und Sprache für die korrekte Ansprache,
das Geschlecht für die Pronomen, der Zeitpunkt des ersten Auftretens für die
Zuordnung. Ohne Namen keine Zuordnung, ohne Zuordnung keine Sperre.

**Der Zeitpunkt der letzten Begrüßung bleibt aus einem Grund, der gegen den
ersten Eindruck spricht: er verhindert Zudringlichkeit.** Er ist der Merker
dafür, dass jemand *heute schon* begrüßt wurde - ohne ihn würde der Agent bei
jeder Nachricht aufs Neue willkommen heißen. Er speichert keinen Inhalt,
sondern nur, dass etwas bereits geschehen ist. Wer ihn löschte, bekäme nicht
weniger Aufmerksamkeit, sondern mehr.

**Der Zeitpunkt der letzten Nachricht bleibt aus demselben Grund.** Er sagt dem
Agenten, ob jemand gerade im Gespräch ist oder lange weg war. Ohne ihn würde die
Person behandelt, als käme sie gerade neu dazu. Er speichert keinen Inhalt, nur
einen Zeitpunkt, und wird bei jeder Chatnachricht überschrieben; ein Verlauf
vergangener Besuche entsteht daraus nicht.

**Der Geburtstagsvermerk wird dagegen mitgelöscht**, und das ist die
Gegenprobe auf dasselbe Prinzip: Er hält fest, wann zuletzt gratuliert wurde,
und setzt einen bekannten Geburtstag voraus. Ist der geleert und gesperrt, hat
der Vermerk keinen Bezug mehr - er wäre eine Spur ohne die Sache, auf die sie
zeigt. Was seine Grundlage verliert, bleibt nicht stehen.

Ein Feld verdient eine eigene Begründung: die **Einstufung**. Sie unterscheidet
sich in der Herkunft von allen übrigen - sie ist keine Angabe der betroffenen
Person, sondern ein Urteil des Agenten über deren Verhalten. Genau deshalb
bleibt sie erhalten.

Würde der Widerspruch sie zurücksetzen, wäre er ein Reset-Knopf: Wer den Chat
stört, widerspricht und wird anschließend wieder wie ein unbeschriebenes Blatt
behandelt - herzlich, arglos, bis von vorn. Die Einstufung ist die Erinnerung
daran, wie sich jemand **anderen gegenüber** verhalten hat, und sie schützt
nicht den Agenten, sondern die übrigen Anwesenden. Das Recht, eigene Daten
löschen zu lassen, erstreckt sich nicht auf die Folgen des eigenen Verhaltens
für Dritte.

Wichtig dabei, und der Grund, warum das kein Stigma ist: **Die Einstufung ist
eine Momentaufnahme, keine Akte.** Sie wird laufend aus dem Verhalten gegenüber
dem Agenten und den übrigen Anwesenden fortgeschrieben und bewegt sich in beide
Richtungen. Wer sich anders verhält, wird anders eingestuft. Sie rastet nicht
ein, und sie kennt keinen Endzustand - dieselbe Beweglichkeit, mit der auch die
Moderationsstufe von selbst wieder sinkt.

Bleibt die ehrliche Restaussage: Entfernen lässt sich die Einstufung nicht auf
Zuruf. Ändern schon - nur eben über den Weg, über den sie entstanden ist. Das
ist gewollt und an dieser Stelle begründet, nicht übersehen.

**Dasselbe gilt für die Moderationsvorgänge**, und es steht hier, weil es im
Widerspruch sonst niemand vermutet: Festgehaltene Verstöße mit Zeitpunkt,
Grund und ausgelöster Maßnahme bleiben. Die Eskalationsstufe sinkt
zeitgesteuert von selbst - aber das ist Zeitablauf, nicht Widerspruch.

Der Grund ist derselbe wie bei der Einstufung, nur deutlicher: Eine
Moderationsakte, die sich auf Zuruf leeren ließe, wäre kein Datenschutz,
sondern ein Reset-Knopf für das eigene Verhalten gegenüber Dritten. Ein
Widerspruch ist kein Freibrief für die Missachtung der Chatregeln.

**Sie ist aber kein Endzustand, und das auf zwei Wegen.** Die Eskalationsstufe
**verblasst von selbst** - je Stufe rund einen Monat ohne neuen Vorgang, und
danach ist sie eine Stufe niedriger. Wer sich länger nichts zuschulden kommen
lässt, steht irgendwann wieder bei null, ohne dass jemand etwas tun müsste.

Und sie lässt sich **aktiv zurücknehmen**: eine Begnadigung senkt die Stufe
sofort um eine. Sie kann vom Agenten selbst ausgehen - er darf begnadigen wie
verwarnen - oder vom Betreiber. Der Vorgang bleibt dabei protokolliert; was
zurückgenommen wird, ist seine **Wirkung**, nicht der Eintrag.

**Dass der Agent selbst begnadigen darf, ist eine Entwurfsentscheidung und
keine Bequemlichkeit.** Ein Moderationssystem, das nur eskalieren kann, ist eine
Einbahnstraße: Jeder Vorgang schiebt die Stufe nach oben, und nur Zeit schiebt
sie zurück.

Der Alltagsfall dahinter ist klein. Jemand spammt Emotes und bekommt eine
Verwarnung - Stufe eins, ohne weitere Folge. Er entschuldigt sich, und der
Agent nimmt sie im selben Gespräch zurück; die Stufe fällt auf null. Ohne
diesen Weg stünde die Verwarnung einen Monat lang da, obwohl die Sache im
nächsten Satz geklärt war.

Die Absicht ist damit ausgesprochen: **Jeder hat eine zweite Chance**, und sie
soll dort stattfinden können, wo der Verstoß stattfand - im Gespräch, nicht
als Verwaltungshandlung.

Damit gilt für die Moderation dieselbe Beweglichkeit wie für die Einstufung:
sie rastet nicht ein. Was bleibt, ist das Protokoll - was sich ändert, ist die
Folge daraus.

### Verlauf, Tagebuch und erfundene Vergangenheit bleiben unberührt

Der Widerspruch wirkt auf das Profil, nicht auf den laufenden Verlauf. Das ist
kein Versehen, sondern folgt aus dem, was der Verlauf ist: ein
**Gesprächsprotokoll**, kein Datensatz über eine Person. Die Zeilen darin
beziehen sich aufeinander. Nimmt man eine Stimme heraus, bleiben Antworten ohne
Frage stehen und Bezüge laufen ins Leere - und genau diese Bezüge sind es, die
eine Reaktion passend machen. Ein bereinigter Verlauf wäre kein datensparsamerer
Verlauf, sondern ein defekter.

Bis 0.6.5.15a entschärfte das die Aufbewahrung selbst: der Verlauf rollte in
einem aktiven Chat binnen Stunden durch, und die Verdrängung erledigte
schneller, was ein Löschbegehren erst hätte anstoßen müssen. **Das gilt nicht
mehr.** Seither rollt der Verlauf nicht, er wird ab einem einstellbaren Umfang
geschnitten, und der ältere Teil wird zu einem Tagebucheintrag verdichtet. Der
Wortlaut verschwindet, sobald das Archiv seinen eingestellten Gesamtumfang
überschreitet, frühestens nach der Frist (Vorgabe 14 Tage) - die
Zusammenfassung bleibt, und mit ihr, wer darin genannt ist.

**Auch das Archiv wird nicht nach Widerspruch gefiltert.** Es ist derselbe
Verlauf, nur älter, und aus demselben Grund systemrelevant: herausgenommene
Zeilen ließen die übrigen ohne Bezug. Sein Verzeichnis nennt je Abschnitt
Zeit, Themen und Beteiligte; eine Zeile darin lebt und stirbt mit ihrer
Datei.

**Das private Gespräch 1:1 erreicht er ebenso wenig.** Kommt darin jemand vor,
steht das im Verlauf, im Tagebuch oder im Archiv des Betreibers, und dort gilt
dasselbe wie hier. Ganz löschen kann es der Betreiber mit „Gespräch leeren“.

**Der Widerspruch erreicht das Tagebuch nicht, und ebenso wenig die erfundene
Vergangenheit.** Er gilt dem, was der Agent im Chat über eine Person
*angesammelt* hat - Vorlieben, Merkmale, Freitext im Profil. Das Tagebuch
ist keine solche Sammlung, sondern eine Zusammenfassung des Geschehens, und
die Verdichtung selbst begrenzt, was darin über Einzelne stehen kann: aus
bis zu rund 50 000 Wortbestandteilen werden einige hundert, und Vorlieben
überleben das nicht. Was bleibt, ist allenfalls, dass jemand unter seinem
Anzeigenamen am Gespräch teilnahm.

**Und dieser Name ist kein fester Bezug.** Jeder kann seinen Anzeigenamen
jederzeit ändern; anders als die Streaming-Plattform erkennt der Agent eine
Person unter einem geänderten Namen **nicht von selbst** wieder. Ein alter
Tagebucheintrag lässt sich dann keinem aktuellen Profil mehr zuordnen.

**Wer möchte, verknüpft den neuen Namen selbst mit dem alten** - mit dem
Befehl `!umbenannt`. Ob beide Namen zur selben Person gehören, prüft die
Chat-Anbindung über die Plattform-Kennung; der Befehl nimmt keinen Namen
entgegen, niemand kann damit also ein fremdes Profil übernehmen (bis
0.7.2.00121-alpha gab es dafür einen [Umweg über das Modell](sicherheit.md#auf-dem-rückweg)). Der Agent bekommt
nur das Namenspaar. Übertragen werden das **Profil** und die
**Moderationsvorgänge** - eine Umbenennung setzt die Eskalationsstufe also
nicht zurück. Ein Widerspruch, der unter einem der beiden Namen eingelegt
wurde, gilt für das verknüpfte Profil weiter. Tagebuch und Verlauf bleiben
unverändert unter dem alten Namen.

**Und wenn ein Name den Besitzer wechselt?** Ein aufgegebener Name kann
später an jemand anderen gehen. Weil der Agent Profile nach Namen führt,
schriebe der Neue sonst in das Profil des Vorgängers weiter. Die
Chat-Anbindung erkennt den Wechsel an der Plattform-Kennung und meldet dem
Agenten **nur, dass** der Name einen neuen Besitzer hat - keine Kennung, keine
Person. Der Agent legt daraufhin Profil und Moderationsvorgänge des
Vorgängers **beiseite**; der Neue beginnt ohne beides. Der Vorgänger kann sein
Profil mit `!umbenannt` unter seinem neuen Namen zurückholen - nur er, weil
allein die Chat-Anbindung über die Kennung entscheidet, wem der Anspruch
zusteht. **Nach 180 Tagen wird ein beiseitegelegtes Profil gelöscht.** Je
Name liegt höchstens eines beiseite; wechselt derselbe Name erneut den
Besitzer, wird das ältere gelöscht. Tagebuch und Verlauf bleiben auch hier
unverändert: Dort kann derselbe Name für zwei Personen stehen, und der Agent
kann sie in Erzählungen verwechseln.

Die erfundene Vergangenheit ist die Hintergrundgeschichte der Persona und
betrifft Zuschauer in der Regel gar nicht. Beide sind **nicht befristet**;
wer dort trotzdem einen Eintrag entfernt haben möchte, wendet sich an den
Betreiber, siehe unten.

Der dritte Grund wiegt schwerer als die beiden ersten, und er gilt für den
Verlauf unverändert: Ein Widerspruch, der den
Verlauf mitnähme, wäre ein Freischein. Der Verlauf ist das Fenster, in dem ein
Verstoß überhaupt sichtbar ist, bevor er als Moderationsvorgang festgehalten
wird. Wer ihn auf Zuruf leeren könnte, könnte den Beleg für sein Verhalten
entfernen, bevor jemand darauf reagiert - stören, widersprechen, unbelastet
weitermachen.

Es ist dasselbe Prinzip wie bei der Einstufung, nur an der Stelle, an der es am
deutlichsten wird: Das Recht, eigene Daten löschen zu lassen, erstreckt sich
nicht darauf, Spuren des eigenen Verhaltens gegenüber Dritten zu beseitigen.

Wer eine vollständige Löschung möchte, muss sich an den Betreiber wenden. Ein
Chat-Befehl dafür fehlt mit Absicht; der Betreiber löscht in der Weboberfläche:

- **das Profil**, samt Sicherung und Kopien. Trägt es einen Widerspruch, muss er
  vorher die Sperre aufheben: Mit dem Profil verschwindet auch sie, und schreibt
  die Person danach wieder im Chat, beginnt ein neues Profil ohne Sperre
- **einzelne Tagebucheinträge, Anekdoten, Archivdateien und Moderationsvorgänge**
- **einzelne Einträge des laufenden Verlaufs**, seit 0.7.0.00053-alpha; vorher
  ließen sie sich dort nur berichtigen. Für die vorige Fassung und die tägliche
  Sicherung gelten die [Fristen oben](#wie-lange)

## Datensparsamkeit im Entwurf

Einiges wird nicht deshalb nicht gespeichert, weil es gelöscht würde, sondern
weil es nie ankommt:

- **Keine Plattform-Anbindung.** Der Server hat keine Zugangsdaten zu Twitch,
  YouTube oder Discord, keine Kanäle, keine Plattform-Schnittstelle. Er sieht
  nur, was ein Client ihm schickt. Schreibt der Betreiber in der Weboberfläche,
  gibt der Server die Nachricht an Streamer.bot weiter, und erst Streamer.bot
  stellt sie mit dem dort angemeldeten Konto in den Twitch-Chat. Ist Streamer.bot
  [gekoppelt](sicherheit.md#zwei-schlüssel-statt-einem), läuft das über dessen eigene
  Verbindung. Sonst kennt der Server nur dessen Adresse und Passwort; dieser Weg ist in der Regel
  unverschlüsselt und gehört deshalb ins eigene Netz, das Passwort selbst geht
  nicht darüber, nur ein daraus errechneter Wert. Ohne Streamer.bot
  erreicht die Nachricht den Twitch-Chat nicht; Remi AI verarbeitet sie wie jede
  andere Chatnachricht.
- **Keine Ausführungsrechte.** Moderationsaktionen werden vom Server
  vorgeschlagen und an den Client übergeben. Ausgeführt werden sie dort. Der
  Server könnte niemanden sperren, selbst wenn er wollte. Mit einem Timeout, Bann oder
  einer Verwarnung geht auch der **Grund** hinaus, den der Agent formuliert, und steht danach bei
  der Plattform. Wer ihn dort sieht und wie lange er bleibt, bestimmt sie.
  Seit 0.8.0.01738-alpha gilt dieser Weg auch für die Twitch-Befehle des Agenten: Umfragen, Vorhersagen und
  Ankündigungen gehen mit seinem Text hinaus, das Aufheben eines Timeouts mit dem Namen, das Anheften mit der Nummer der
  Nachricht.
- **Rollen und Nummern nur auf Zeit.** Seit 0.8.0.01738-alpha schickt der Client zu jeder Chatnachricht ihre Nummer und die
  Rolle des Absenders mit: Zuschauer, VIP, Mod oder Streamer. Beides steht nur im Arbeitsspeicher, für die letzten
  500 Nachrichten zusammen mit Name und Text, und nie im Profil. Dasselbe gilt für die angeheftete Nachricht, die die
  Oberfläche zeigt.
- **Keine Identitäten.** Gespeichert werden Chat-Anzeigenamen. Ob dahinter eine
  reale Person steht und welche, weiß der Server nicht.
- **Keine sensiblen Angaben im Chat.** Die Chatregeln, die vor dem ersten
  Schreiben zu bestätigen sind, untersagen ausdrücklich, sensible Daten wie
  eine Adresse zu nennen. Was der Agent nie zu lesen bekommt, kann er weder
  speichern noch verdichten.

Das ist kein Zufall, sondern folgt aus der Architektur: Der Client liefert
Ereignisse und führt Aktionen aus, der Server hält den Zustand. Wo keine
Verbindung besteht, entstehen auch keine Daten.

## Was der Betreiber entscheiden muss

Diese Software ist kein Dienst. Sie läuft auf der Maschine einer Person, und
diese Person ist es, die gegenüber den Zuschauern verantwortlich ist. Das Papier
kann deshalb nicht erklären, ein Betrieb sei „datenschutzkonform" - das hängt
davon ab, wie er aufgesetzt wird.

Was ein Betreiber vor dem Produktivbetrieb für sich klären sollte:

- **Zweck und Rechtsgrundlage.** Warum werden Zuschauerdaten gespeichert, und
  worauf stützt sich das?
- **Transparenz.** Wissen die Zuschauer, dass ein Agent mitliest und sich Dinge
  merkt? Kennen sie den Weg zum Widerspruch?
- **Erkennbarkeit der KI.** Ist erkennbar, dass die Antworten von einem
  Sprachmodell stammen? Das ist eine eigene Pflicht aus einem eigenen
  Rechtsakt - sie fällt nicht mit der Datenschutz-Transparenz zusammen und
  gilt auch dann, wenn gar nichts gespeichert würde. Siehe unten.
- **Auftragsverarbeitung.** Welche Anbieter sind eingebunden, was übertragen
  sie, und liegen die nötigen Vereinbarungen vor? Es können **vier** sein --
  Erkennung, Sprachmodell, Stimme und Gedächtnispflege sind getrennt
  einstellbar und müssen nicht demselben Haus gehören. Bekommt die
  [Vorentscheidung im Chat](#die-vorentscheidung-im-chat) einen eigenen
  Endpunkt, ist es ein fünfter. Der Betrieb mit einem
  lokalen Sprachmodell verkleinert diese Frage erheblich; der vollständig
  lokale Betrieb lässt sie entfallen.
- **Betrieb für andere.** Wer Remi AI für einen anderen Streamer betreibt,
  verarbeitet dessen Zuschauerdaten und sieht sie auch: Das Konto der
  Weboberfläche zeigt alles, und getrennte Bereiche für mehrere Streamer gibt es
  nicht. Dafür braucht es eine eigene Installation je Streamer, eine Vereinbarung
  mit ihm und die Klärung, wer Auskunft gibt und löscht.
- **Auskunft und Löschung.** Wie wird eine Anfrage beantwortet, und wer kommt an
  die Dateien?
- **Eigene Skripte.** Ein [eigenes Skript](sicherheit.md#erweiterungen-und-eigene-skripte) kann
  speichern und senden, was sein Autor will. Dieses Papier beschreibt das nicht; wer eines
  freigibt, verantwortet es selbst.
- **Aufbewahrung.** Profile bleiben unbefristet. Ist das gewollt?

Die technischen Voraussetzungen - lokale Verarbeitung, wo möglich; Widerspruch
per Befehl; keine Plattform-Anbindung - sind vorhanden. Die Entscheidungen
darüber sind es nicht, und sie lassen sich nicht in Software auslagern.

## Erkennbarkeit der KI

Antworten, die ein Sprachmodell erzeugt hat, werden im Chat sichtbar
gekennzeichnet. Das ist die Voreinstellung; der Betreiber kann sie abschalten,
weil die zugrunde liegende Pflicht regional gilt und nicht überall besteht. Wo
sie besteht, bleibt sie seine Pflicht — die Software nimmt sie ihm nicht ab, sie
erfüllt sie nur, solange er sie eingeschaltet lässt.

Drei Entwurfsentscheidungen dahinter sind erwähnenswert:

**Die Kennzeichnung sitzt im Server, nicht im Client.** Die Schnittstelle ist
dokumentiert und wird von selbstgebauten Clients bedient - eine Lösung auf der
Clientseite könnte schlicht vergessen werden. Serverseitig gilt sie für jeden
angeschlossenen Client, auch für den, den es noch nicht gibt.

**Sie steht nicht im Prompt.** Eine Anweisung „kennzeichne dich als KI" hinge
davon ab, dass das Modell sie befolgt - und wäre damit ein Ziel für genau die
Angriffe, gegen die sich der Rest des Systems wehrt. Wer den Agenten dazu
brächte, seine Kennzeichnung wegzulassen, hätte keine Nettigkeit gewonnen,
sondern eine Rechtspflicht ausgehebelt. Sie wird deshalb im Code an die fertige
Antwort gesetzt, außerhalb der Reichweite des Modells. Dasselbe Prinzip wie
überall sonst: [der Server entscheidet, nicht das Modell](technik.md#das-modell-schlägt-vor-der-server-entscheidet).

**Gekennzeichnet wird, was das Modell erzeugt hat - nicht alles, was der Bot
sagt.** Befehlsbestätigungen, Fehlermeldungen und feste Texte bekommen die
Markierung nicht. Ein Zeichen, das auf jeder Ausgabe steht, sagt nichts mehr
darüber aus, wie sie entstanden ist; es würde das Signal nicht vereinheitlichen,
sondern entwerten.

Die Markierung deckt den Chat ab. Für die gesprochene Ausgabe gibt es kein
Gegenstück im Text - dort trägt die Erkennbarkeit der Kontext, in dem der Agent
auftritt, und die Hinweise, die der Betreiber außerhalb des Chats platziert.

**Umfragen und Vorhersagen tragen keine Markierung.** Seit 0.8.0.01738-alpha kann der Agent beides
auf Twitch starten, auch von sich aus. Titel und Antworten stammen dann vom Modell, erscheinen aber
unter dem Konto des Streamers und ohne Hinweis darauf. Ankündigungen sind dagegen gekennzeichnet wie
jede andere Antwort. Wer das nicht möchte, schaltet die beiden Befehle ab.

**Und wenn jemand direkt fragt?** Seit 0.7.2.00102-alpha bekommt das Modell dafür
bei jeder Persona eine feste Regel, und sie hängt an der Kennzeichnung:

| Kennzeichnung | Auf die Frage „Bist du eine KI?“ |
| --- | --- |
| **an** (Vorgabe) | Der Agent bleibt in der Rolle und weicht aus, weder ja noch nein. Im Chat steht die Antwort schon vor jeder Nachricht |
| **aus** | Fragt jemand ernsthaft, darf er zugeben, eine KI zu sein |

**In beiden Fällen soll er nie behaupten, ein Mensch zu sein.** Zwei Einschränkungen
gehören dazu. Anders als die Kennzeichnung ist das eine Anweisung an das Modell, und
ein Modell kann sie verfehlen; verlassen sollte sich darauf niemand. Und das
Ausweichen gilt auch für die **gesprochene** Antwort, vor der keine Markierung steht.
Umso mehr kommt es dort auf die Hinweise des Betreibers an.

## Weiter

- [Technik](technik.md) - wie das Protokoll funktioniert
- [Sicherheit](sicherheit.md) - das Bedrohungsmodell und die Durchsetzung
