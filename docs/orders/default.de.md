---
# cSpell:locale de
---

[](){ #cmd-default-de-id }

# `DEFAULT`

**`DEFAULT`**`"`*`befehl`*`"`

`DEFAULT` ändert den [Befehl][orders-de-id], den eine Einheit normalerweise *in der nächsten Woche* ausführen würde:

## Zugvorlage und Default-Befehle

Nachdem ich meine Befehle eingeschickt habe und der Server die Auswertung erstellt hat, kommen für jede Einheit bestimmte Befehle zurück.
Das sind die Default-Befehle.
Sie werden in der nächsten Woche ausgeführt, falls du *für diese Einheit* keine Befehle einschickst.
Die Default-Befehle bekommst du mit dem Report als Textdatei (auch Zugvorlage oder Befehlsvorlage genannt) zugeschickt, falls du sie nicht mit [`ZUGVORLAGE NICHT`][cmd-option-de-id] abgeschaltet hast.
Außerdem sind sie im Computerreport (CR) enthalten.
Der Normalreport (NR) enthält immer nur den ersten langen Default-Befehl. Man kann dort also nicht alle Default-Befehle sehen.

In die Default-Befehle einer Einheit werden normalerweise alle [langen Befehle][short-and-long-orders-de-id] übernommen.
Ausgenommen davon sind `ATTACKIERE`, `FOLGE` und `NACH`.
Außerdem werden alle [`//`][cmd-comment-with-slashes-de-id]-Kommentare und alle Befehle, die mit @ beginnen übernommen.
Die Schreibweise wird dabei möglicherweise standardisiert.

Eingeschickte Befehle:

```text
EINHEIT abc
; diese Woche nur 10
kAufe 10 Bals
VERKAUFE 100 Öl
// nächste Woche mehr Balsam kaufen
@GIB xyz ALLES Balsam ; Transporter
GIB abc 100 Silber
REKRUTIERE 1
```

Default-Befehle der nächsten Woche

```text
EINHEIT abc
KAUFE 10 Bals
VERKAUFE 100 Öl
// nächste Woche mehr Balsam kaufen
@GIB xyz ALLES Balsam ; Transporter
```

Was passiert, wenn eine Einheit mehrere lange Befehle erhalten hat, obwohl das nicht vorgesehen ist (zum Beispiel LERNE und ARBEITE), ist übrigens nicht genau definiert.
Das Gleiche gilt für sonstige ungültige Befehle.

## Der Befehl DEFAULT

Der Befehl DEFAULT ändert dieses Verhalten, indem die Default-Befehle, die vom Server zurückkommen, verändert werden.
Wenn die Einheit einen `DEFAULT`-Befehl bekommen hat, werden ihre **langen** Befehle nicht in die Vorlage übernommen.
[Lange Kommentare][cmd-comment-with-slashes-de-id] (mit `//`) und kurze `@`-Befehle werden dagegen übernommen.
Die gegebenen Befehle werden dabei bis zu einem gewissen Grade validiert.
Ungültige Befehle werden also nicht übernommen.
Diese Prüfung hat jedoch Grenzen, es ist besser, sich nicht darauf zu verlassen.

Man kann auch kurze Befehle mit dem Befehl `DEFAULT` einfügen.

Eingeschickte Befehle:

```text
EINHEIT abc
; diese Woche nur 10
Kaufe 10 Balsam
VERKAUFE 100 Öl
// nächste Woche lernen
@GIB xyz ALLES Balsam ; Transporter
GIB abc 100 Silber
REKRUTIERE 1
DEFAULT "GIB 123 50 Silber; nicht vergessen"
DEFAULT "LERNE Handel" ; löscht KAUFE und VERKAUFE
DEFAULT "XXX" ; kein Befehl, wird nicht übernommen
```

Default-Befehle der nächsten Woche

```text
EINHEIT abc
GIB 123 50 Silber; nicht vergessen
LERNE Handel
// nächste Woche lernen
@GIB xyz ALLES Balsam ; Transporter
```

Falls deine Default-Befehle Anführungszeichen enthalten müssen, gibt es ein paar Wege, das derzeit zu erreichen:

```text
DEFAULT "ZAUBERE 'Erschaffe einen Ring der Unsichtbarkeit'"
DEFAULT 'ZAUBERE "Erschaffe einen Ring der Unsichtbarkeit"'
DEFAULT "BENENNE EINHEIT \"Bob's Builders\""
DEFAULT "MACHE 1 'Wasser des Lebens'"
```

## Der Befehl NACH

Der NACH-Befehl spielt eine besondere Rolle: Er wird nicht in die Vorlage übernommen.
Stattdessen werden die langen Befehle übernommen, die die Einheit in der letzten Woche in der Vorlage hatte, allerdings nur lange Befehle.

Default-Befehle:

```text
LERNE Reiten
@GIB 0 10 Silber
// no comment
```

Eingeschickte Befehle:

```text
NACH o
```

Default-Befehle der nächsten Woche:

```text
LERNE Reiten
```

Was passiert, wenn sowohl NACH als auch DEFAULT im Spiel ist?

Vorlage:

```text
ARBEITE
// jetzt nach westen
```

Eingeschickte Befehle:

```text
DEFAULT "LERNE Ausdauer"
// nun lernen
NACH w
```

Default-Befehle der nächsten Woche:

```text
LERNE Ausdauer
// nun lernen
```

`DEFAULT` löscht also auch hier die *langen* Default-Befehle (hier `ARBEITE`) und setzt sie neu.

Es ist möglich, NACH mit DEFAULT zu setzen.

Vorlage:

```text
ARBEITE
@GIB 0 1 Silber
```

Eingeschickte Befehle:

```text
DEFAULT "NACH o"
ARBEITE
@GIB 0 2 Silber
```

Default-Befehle der nächsten Woche:

```text
NACH o
@GIB 0 2 Silber
```

Default-Befehle der übernächsten Woche, wenn sonst keine Befehle für die Einheit eingeschickt werden:

```text
@GIB 0 2 Silber
```

Auch hier würde die Einheit also dann keinen langen Befehl ausführen.

!!! note "Hinweis"
    Es gibt eine Obergrenze an Befehlen, die für eine Einheit gespeichert werden.  
    Diese liegt derzeit bei 128 Befehlen, was für die meisten Zwecke leicht ausreichen sollte.  

Spielererfahrung (Solthar):

`DEFAULT DEFAULT` ???

Ist es möglich, `DEFAULT`-Befehle zu schachteln, um für mehrere Wochen im Voraus Befehle zu machen?
Nun, so etwas wie `DEFAULT "DEFAULT 'LERNE Ausdauer'"` funktioniert anscheinend, wie man es erwarten würde, aber die Spielleitung möchte lieber keine Garantien dafür abgeben.
Bitte schicke keine Bugreports ein, falls so etwas nicht so klappt, wie du erwartet hast.
Für solche Vorhaben sind Skriptsprachen wie [Vorlage][vorlage-de-id], [Extended-Commands-Plugin][extended-commands-de-id] oder [fftools][fftools-de-id] besser geeignet.

## Siehe auch

- [Befehl][orders-de-id]
- [Befehle einschicken][sending-orders-de-id]

<!-- From [https://wiki.eressea.de/index.php?title=DEFAULT&oldid=16788] -->
