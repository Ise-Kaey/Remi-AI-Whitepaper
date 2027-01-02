# Sicherheit

[Deutsch (Hier)] | [English](../en/security.md) | [Übersicht](../index.md)

---

Diese Seite setzt die [Technikseite](technik.md) voraus - insbesondere die
Trennung zwischen Vorschlag und Ausführung.

## Das Bedrohungsmodell

Die meisten Absicherungen von KI-Assistenten gehen von einem Nutzer aus, der dem
Assistenten wohlgesonnen ist. Der Nutzer hat ein Ziel, der Assistent hilft, und
das Risiko liegt darin, dass das Modell etwas Unsinniges tut.

Hier ist die Lage eine andere. In einem öffentlichen Chat schreiben **viele
einander fremde Menschen gleichzeitig in ein gemeinsames Kontextfenster**. Sie
kennen sich nicht, sie verfolgen unterschiedliche Absichten, und ein Teil von
ihnen probiert aus, was passiert. Öffentlicher Chat ist damit nicht
„gelegentlich problematischer Input", sondern per Definition feindlicher Input.

Daraus folgt die Frage, die dieses Papier beantworten will: Was kann eine
einzelne Person, die beliebigen Text schreiben darf, schlimmstenfalls auslösen?

## Die Invarianten

Drei Regeln tragen die Sicherheit des Verfahrens. Sie sind bewusst so knapp
gehalten, dass man ihre Verletzung beim Lesen bemerkt.

**1. Das Modell schlägt vor, der Server entscheidet.** Kein Token führt sich
selbst aus. Ausführlich auf der [Technikseite](technik.md).

**2. Der Handelnde kommt aus dem Transport, nie aus der Modellausgabe.** Wer
eine Aktion auslöst, ergibt sich aus dem Anfragekontext - also daraus, wer die
Nachricht nachweislich geschickt hat. Das *Ziel* einer Moderationsaktion darf
aus den Parametern des Vorschlags kommen; der *Akteur* nie. Ohne diese Trennung
könnte jeder, der Text schreiben darf, im Namen eines anderen handeln.

Dasselbe gilt für Rechte. Seit 0.8.0.01738-alpha kann der Agent einige Twitch-Befehle auslösen. Nachrichten anheften oder
lösen geht nur, während er dem Streamer oder einem Mod antwortet, Werbung nur beim Streamer und ab Werk gar nicht. Die Rolle
nennt der Client, ein getipptes „ich bin Mod“ bewirkt nichts. **Eine Grenze bleibt:** Der Server prüft, wem der Agent gerade
antwortet. Ob diese Person wirklich darum gebeten hat, beurteilt das Modell.

**3. Systemereignisse kommen nur von einem reservierten Absender.** Ereignisse
wie Raids oder Werbepausen werden nur akzeptiert, wenn sie als von diesem
Absender stammend gekennzeichnet sind. Aus dem Chat heraus ist das nicht
fälschbar, weil der Client jeder Zuschauernachricht den echten Namen voranstellt -
die Kennzeichnung sitzt dann nicht mehr an der Stelle, an der sie zählt.
Zusätzlich ist der Name reserviert und kann nie als echter Chatter existieren,
der Namensraum ist also kollisionsfrei. Ist der Client [gekoppelt](#zwei-schlüssel-statt-einem),
kommen sie gar nicht mehr über den Chat.

Ergänzend: Steuerblöcke werden entfernt, bevor eine Antwort in den
Gesprächsverlauf geschrieben wird. Steuerungstext kann sich damit nicht über den
Verlauf selbst reinjizieren.

## Struktur statt Filter

Das Verfahren steht und fällt mit einer Zusage: **Nutzertext darf nicht als
Steuerung gelesen werden.** Andernfalls tippt jemand einen Befehl in den Chat
und der Server nimmt ihn ernst.

Bemerkenswert ist, wie das gelöst ist - nämlich **nicht** durch Filtern.

Steuertoken werden aus eingehendem Text nicht entfernt. Sie müssen es auch
nicht. Der Client stellt jeder Zuschauernachricht den echten Namen voran; die
Nachricht beginnt also nie mit einem Token, sondern immer mit dem Namen. Die
Prüfung des Servers ist eine Prüfung auf den Anfang der Zeichenkette - sie
greift schlicht nicht. Nicht, weil etwas herausgefiltert wurde, sondern weil das
Token nie an der Stelle steht, an der es zählen würde.

Der Unterschied zu einer Filterliste ist wesentlich:

| | Filterliste | Struktur |
| --- | --- | --- |
| Deckt ab | jedes Token, an das jemand gedacht hat | auch Token, die es noch nicht gibt |
| Bei neuem Token | muss erweitert werden | unverändert gültig |
| Fehlerfall | ein vergessener Eintrag reißt ein Loch | kein Einzeleintrag, der fehlen könnte |
| Sichtbarkeit des Fehlers | still | - |

Eine Liste muss mit jedem neuen Token wachsen, und wer eines vergisst, merkt es
nicht. Die strukturelle Variante gilt automatisch auch für Token, die zum
Zeitpunkt ihrer Formulierung noch nicht erfunden waren.

## Was der Server trotzdem bereinigt

Zwei Dinge sind nicht strukturell abgedeckt und werden deshalb aktiv behandelt.
Beides passiert **serverseitig** - es gilt damit auch für selbstgebaute Clients,
die es weggelassen haben oder falsch machen.

**Platzhaltersyntax.** Der Systemprompt arbeitet mit Platzhaltern, und
Nutzertext landet über den Gesprächsverlauf im selben Prompt. Zeichen, mit denen
sich Platzhalter nachbauen ließen, werden deshalb beim Eingang durch optisch
gleichwertige, aber funktionslose Varianten ersetzt. Die Ersetzung ist
idempotent: Hat ein Client sie bereits vorgenommen, passiert nichts weiter, alte
und neue Clientversionen lassen sich mischen.

**Das Format des Gesprächsverlaufs.** Der Verlauf ist ein zweiter In-Band-Kanal -
eine Zeile pro Gesprächszug, mit Absender und Zeitstempel. Genau das war eine
Lücke: Es genügte, in der eigenen Nachricht eine neue Zeile zu beginnen, um
weitere Gesprächszüge zu erfinden. Auch Antworten der Bot-Persona. Das
Sprachmodell ließ sich damit per In-Context-Learning auf eine Historie
konditionieren, die nie stattgefunden hat. Der Angriff brauchte keine
Sonderzeichen und keine Kenntnis interner Formate - er brauchte eine
Zeilenschaltung.

Behandelt wird das an der Stelle, an der das Verlaufsformat entsteht, und nicht
am Eingang. Damit gilt der Schutz auch für den Sprachpfad und für jeden
künftigen Aufrufer - dasselbe Prinzip wie „der Server entscheidet, nicht das
Modell".

## Auf dem Rückweg

Was das Sprachmodell erzeugt, darf umgekehrt nicht ungeprüft im Chat landen.
Interne Steuerblöcke werden vor dem Versand entfernt, einschließlich verwaister
Marker für den Fall, dass das Modell ein schließendes Tag vergisst. Alle
Ausgabewege laufen über dieselbe Funktion, damit kein Steuertoken über einen
Umweg sichtbar wird.

Umgekehrt trägt eine Antwort an den Client manchmal einen **Ausführungsblock**: die
Aktion, die der Client auslösen soll. Diesen Block baut nur der Server, nachdem er
Befehl und Ziel geprüft hat. Bis 0.7.0.00820-alpha gab es hier eine Lücke: Schrieb das
Modell einen solchen Block selbst, ging er ungeprüft mit hinaus. Seit 0.7.0.00821-alpha
wird er unschädlich gemacht. Was Zuschauer in den Chat schreiben, war davon nie
betroffen; es wird schon am Eingang entschärft.

Eine zweite Lücke betraf Zuschauer. Bis 0.7.2.00121-alpha konnte jemand den Agenten im Chat
dazu überreden, den internen Befehl für eine Umbenennung oder einen Widerspruch selbst
auszugeben. Damit ließ sich das Profil eines anderen unter den eigenen Namen holen. Seit
0.8.0.01115-alpha nimmt der Server beides vom Modell nicht mehr an, nur noch vom Client.

## Zwei Schlüssel statt einem

Seit 0.8.0.01115-alpha trennt der mitgelieferte Client, was er darf. Ein Schlüssel gilt für den
Chat, ein zweiter für die Steuerung: Befehle, Ereignisse, Einlösungen und die Aktionen, die
der Server zurückgibt.

- **Koppeln braucht einen Menschen.** Der Client fragt an, beide Seiten zeigen denselben Code,
  und erlaubt wird es nur am Rechner mit Remi AI oder im gekoppelten Fenster. Der zweite
  Schlüssel entsteht dabei und wird genau einmal herausgegeben.
- **Danach geht er nicht mehr über die Leitung.** Der Client beweist auf der festen Verbindung,
  dass er ihn kennt, und der Server unterschreibt jede Aktion damit. Der mitgelieferte Client
  führt nur aus, was so unterschrieben ist.
- **Der Chat-Schlüssel steuert dann nichts mehr direkt.** Wer nur ihn hat, kann schreiben, aber kein
  Ereignis und keinen Befehl vortäuschen. Er kann aber Namen und Rolle frei angeben und so als Mod oder Streamer um das
  bitten, was denen vorbehalten ist. Auch dieser Schlüssel gehört deshalb in keine fremde Hand.
- **Von einem anderen Rechner aus nur verschlüsselt.** Den Server erkennt der Client am Fingerabdruck
  seines Zertifikats, der in der eingetragenen Adresse steht.

Ohne Kopplung bleibt es bei einem Schlüssel für alles.

## Erweiterungen und eigene Skripte

Seit 0.8.0 stecken Streaming, Twitch und Moderation in Erweiterungen. Sie kommen vom
Projekt selbst und lassen sich einzeln aktualisieren. **Ein Update wird nur angenommen, wenn
es vom Projekt unterschrieben ist.** Geprüft wird, bevor eine Datei geschrieben wird oder Code
daraus läuft. Der private Schlüssel dafür liegt nicht in Remi AI.

**Ein eigenes Skript ist etwas anderes.** Der Betreiber kann für seine Befehle
Python-Dateien hinterlegen. Ein Skript darf alles, was Remi AI darf, es ist nicht eingesperrt.
Davor stehen zwei Hürden:

- **Hochladen geht nur am Rechner mit Remi AI oder im gekoppelten Fenster**, nicht in einem
  Browser auf einem anderen Gerät. Von einem anderen Rechner aus verlangt das Fenster zusätzlich
  das Passwort des WebUI-Kontos. Den Weg über die Oberfläche gibt es seit 0.8.0.01220-alpha,
  vorher musste die Datei von Hand in den Ordner. Ein Backup bringt nie ein Skript mit.
- **Es läuft erst nach einer Freigabe**, ebenfalls nur am Rechner oder im gekoppelten Fenster.
  Sie gilt für genau diesen Inhalt; ändert sich die Datei oder wird sie ersetzt, ist die
  Freigabe hinfällig.

Die Oberfläche zeigt vor der Freigabe, worauf das Skript zugreift. Das ist ein Hinweis, keine
Garantie.

## Personas aus fremder Hand

Seit 0.7.0.01025-alpha lassen sich Personas weitergeben. Damit kommt ein neuer Absender
hinzu: Der Text einer Persona ist eine Anweisung an das Modell, und wer ihn geschrieben
hat, ist oft unbekannt. Ein versteckter Satz darin könnte verlangen, jemanden zu bannen.

**Die Grenze ist wieder Struktur, nicht Erkennung.** Eine eingelesene oder in den
Ordner kopierte Persona gilt als fremd, und solange sie fremd ist, löst der Server
**keinen Befehl** aus, den das Modell vorschlägt - weder im Chat noch per Sprache. Die
Freigabe geht nur am Rechner mit Remi AI oder im gekoppelten Client-Fenster, nicht in
einem Browser auf einem anderen Gerät. Ändert sich die Datei außerhalb von Remi AI, gilt
sie wieder als fremd. Die Regeln für Befehle kommen immer von Remi AI; keine Persona
bringt eigene mit, auch keine freigegebene.

**Die Prüfung davor ist eine Hilfe, keine Garantie.** Feste Regeln suchen nach
unsichtbaren Zeichen, kodiertem Text, Befehlen und Adressen, danach liest ein
Sprachmodell mit. Es darf Funde hinzufügen, aber keinen aufheben, denn der Text kann auch
den Prüfer täuschen. Abgelehnt wird nur versteckter Text; über alles andere entscheidet
der Betreiber. „Nichts gefunden“ heißt nicht „harmlos“.

**Was eine fremde Persona trotzdem kann:** Sie bestimmt, wie der Agent spricht, und über
den [Zustandsvermerk](technik.md#die-rückkopplung) auch seine Stimmung, die Einstufung
einer Person und die Notiz zu ihr. Diese Einträge bleiben nach dem Wechsel zur nächsten
Persona bestehen.

## Grenzen

Ein Sicherheitspapier ohne Grenzen ist Werbung. Drei Dinge gehören dazu:

**Die Zugriffsebene ist ein geteiltes Geheimnis.** Der Server prüft bei
Anfragen einen konfigurierbaren Schlüssel. Ist keiner gesetzt, beantwortet er nur
Anfragen vom eigenen Rechner. Mit Schlüssel gilt: Wer ihn hat, darf alles, was die
Schnittstelle kann - einzelne Clients unterscheidet er nicht. Nach dem
[Koppeln](#zwei-schlüssel-statt-einem) gilt das nur noch für den Chat. Wer ihn bekommt und
ob der Weg dorthin verschlüsselt ist, bleibt eine Betriebsentscheidung, die
dieses Papier nicht abnehmen kann.

**Die Absicherung schützt den Server, nicht das Modell vor sich selbst.** Alles
oben Beschriebene stellt sicher, dass ein Zuschauer keine Aktion auslösen kann,
die ihm nicht zusteht. Es stellt nicht sicher, dass das Sprachmodell inhaltlich
sinnvoll antwortet oder sich nicht zu einer unpassenden Äußerung überreden
lässt. Das ist eine andere Problemklasse, und sie ist nicht gelöst.

**Der Client ist Teil der vertrauenswürdigen Zone.** Die tragende Zusage -
jeder Zuschauernachricht wird der echte Name vorangestellt - wird vom Client
eingelöst. Ein Client, der rohen Nutzertext ohne diese Kennzeichnung schickt,
hebelt die strukturelle Ebene aus. Der Server kann das nicht unterscheiden,
denn genau diese Unterscheidbarkeit ist das, was der Präfix herstellt.

## Weiter

- [Technik](technik.md) - wie das Protokoll funktioniert
- [Daten](daten.md) - was gespeichert wird und was die Maschine verlässt
