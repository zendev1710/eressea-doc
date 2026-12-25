---
# cSpell:locale de
---

[](){ #alchemy-de-id }

# Alchemie

In Eressea ist Alchemie die Kunst, natürliche Substanzen (Kräuter) in Tränke zu verwandeln.

[](){ #potions-de-id }

## Tränke

In der Welt von Eressea sind alchemistische Tränke nicht nur einfache Gebräue.  
Sie sind mächtige Werkzeuge, die das Blatt wenden und das Schicksal eines Volkes stark beeinflussen können, zum Beispiel zur Unterstützung der Produktion, zur Stärkung der Truppen im Kampf oder um ein Volk besser gedeihen zu lassen.  

Tränke werden mit Hilfe von [Kräutern][herbs-de-id] und anderen Zutaten gebraut und können dann von jeder Einheit benutzt werden. Um einen Trank herstellen zu können, braucht man das Talent [Alchemie][alchemy-de-id].  

Um die benötigten Kräuter finden zu können, braucht man das Talent [Kräuterkunde][skill-herbalism-de-id].

Tränke werden mit dem Befehl [`MACHE "<Trank>"`][cmd-make-de-id] hergestellt.  

Pro Trank braucht man diverse Zutaten.  
Welche dies sind, erfährt man aus den Rezepten, die man mit Erlangen einer neuen Stufe im Talent Alchemie automatisch für diese Stufe bekommt.  
Später kann man sie sich mit dem Befehl [`ZEIGE`][cmd-show-de-id] anzeigen lassen.  

Um einen Trank herstellen zu können, muss die Stufe des Alchemisten **doppelt so hoch** sein wie die Stufe des Trankes.  

Ein Alchemist kann jede Runde Talentstufe/(2 x Trankstufe) Tränke herstellen.  

Ein Alchemist der Stufe 6 kann also maximal einen Trank der Stufe 3, einen der zweiten Stufe oder drei Tränke der ersten Stufe herstellen.

!!! tip "Tipp"
    Tränke werden mit dem Befehl [`BENUTZE [anzahl] "Trank" [einheit-nr]`][cmd-use-de-id] angewendet.  

Die Einheitennummer ist dabei nur bei Dumpfbackenbrot anzugeben, da dies der einzige Trank ist, der auf andere Einheiten wirkt.  
Ein Trank lässt sich nicht auf mehrere Einheiten aufteilen - man kann aber nach der Trank-Benutzung eine große Einheit in mehrere kleinere Einheiten aufteilen:
$$
N = \frac{T_{\text{Einheit}}}{Stufe_{\text{trank}}*2}
$$

Tränke können der Einheit nutzen, die sie anwendet, auf andere Einheiten wirken (Dumpfbackenbrot) oder sich auf eine Region beziehen - hier wird der Effekt in der Region erzielt, in der sich die Einheit bei Zugbeginn aufhält.

Ein Trank wirkt normalerweise für 10 Personen bzw. Gegenstände (dies ist in den Rezepten auch angegeben), und zwar in der Runde, in der er benutzt wurde.  
Tränke, die auf die Gegenstände einer Einheit wirken, verfallen, wenn sie nicht benutzt werden können, weil die Einheit diese Gegenstände nicht (mehr) hat.  
Viele Tränke wirken so, dass zu viele Personen in der Einheit nichts ausmachen, d.h. bei 12 Personen und einem Trank (wirkt für 10) betrifft die Wirkung eben nur 10 der 12 Leute.  
Beim "Berserkerblut" ist dies nicht möglich, da im Kampf die Beteiligten nicht als Einheit auftreten.  
Hier ist es notwendig, dass vor dem Kampf alle Personen der Einheit die Wirkung des Trankes haben, da er sonst nicht wirkt!

Die "Restwirkung" von Tränken verfällt nicht bei allen Tränken, so dass z.B. eine Person nach Anwendung von einem Gehirnschmalz oder Schaffenstrunk zehn Wochen von der Wirkung profitieren kann.

## Liste der Tränke

Nachfolgend finden Sie die Liste der Tränke in aufsteigender Reihenfolge ihrer Stufe.

### Stufe 1

[](){ #potions-goliath-water-de-id }

#### Goliathwasser

:   10 Leute Tragkraft wie Pferde.  

*Stufe:* **1**.  
*Wirkung:* **Einheit**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Fjordwuchs][herbs-fjord-fungus-de-id]
- [Gurgelkraut][herbs-bugleweed-de-id]

[](){ #potions-seven-mile-tea-de-id }

#### Siebenmeilentee

:   10 Leute schnell wie Pferde.  

*Stufe:* **1**.  
*Wirkung:* **Einheit**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Blauer Baumringel][herbs-cobalt-fungus-de-id]
- [Windbeutel][herbs-windbag-de-id]

[](){ #potions-potion-of-truth-de-id }

#### Trank der Wahrheit

:   ***Dieser Trank hat schon seit einiger Zeit keine Funktion mehr***.

*Stufe:* 1.  
*Wirkung:* Region.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Fjordwuchs][herbs-fjord-fungus-de-id]
- [Flachwurz][herbs-flatroot-de-id]

[](){ #potions-water-of-life-de-id }

#### Wasser des Lebens

:   macht aus 10 Holz/Mallorn 10 Schößlinge/Mallornschößlinge.  

*Stufe:* **1**.  
*Wirkung:* **Region**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Elfenlieb][herbs-elvendear-de-id]
- [Knotiger Saugwurz][herbs-knotroot-de-id]

### Stufe 2

[](){ #potions-peasant-blood-de-id }

#### Bauernblut

:   bis zu 100 Dämonen brauchen keinen Bauern zum Fraß.  

*Stufe:* **2**.  
*Wirkung:* **Einheit**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Zutaten:

- Bauer
- [Blauer Baumringel][herbs-cobalt-fungus-de-id]
- [Fjordwuchs][herbs-fjord-fungus-de-id]
- [Höhlenglimm][herbs-cave-lichen-de-id]

[](){ #potions-busybeer-de-id }

#### Schaffenstrunk

:   verdoppelt Produktivität von 10 Leuten (nur bei `MACHE`).  

*Stufe:* **2**.  
*Wirkung:* **Einheit**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Alraune][herbs-mandrake-de-id]
- [Spaltwachs][herbs-gapgrowth-de-id]
- [Würziger Wagemut][herbs-tangy-temerity-de-id]

[](){ #potions-ointment-de-id }

#### Wundsalbe

:   bringt bis zu 400 Trefferpunkte zurück.  

*Stufe:* **2**.  
*Wirkung:* **Einheit**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Blauer Baumringel][herbs-cobalt-fungus-de-id]
- [Weißer Wüterich][herbs-white-hemlocks-de-id]
- [Würziger Wagemut][herbs-tangy-temerity-de-id]

### Stufe 3

[](){ #potions-berserkers-blood-de-id }

#### Berserkerblut

:   10 Leute im Kampf Angriff +1.  

*Stufe:* **3**.  
*Wirkung:* **Einheit**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Alraune][herbs-mandrake-de-id]
- [Flachwurz][herbs-flatroot-de-id]
- [Sandfäule][herbs-sand-reeker-de-id]
- [Weißer Wüterich][herbs-white-hemlocks-de-id]

[](){ #potions-duncebun-de-id }

#### Dumpfbackenbrot

:   bei 10 Leuten: kein Lernen oder Lehrer bringt nichts oder vergessen 1 Woche des besten Talents.  

*Stufe:* **3**.  
*Wirkung:* **(fremde) Einheit**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Eulenauge][herbs-owlsgaze-de-id]
- [Fjordwuchs][herbs-fjord-fungus-de-id]
- [Grüner Spinnerich][herbs-spider-ivy-de-id]
- [Höhlenglimm][herbs-cave-lichen-de-id]

[](){ #potions-brain-wax-de-id }

#### Gehirnschmalz

:   erhöhte Lernchance für 10 Personen.  

*Stufe:* **3**.  
*Wirkung:* **Einheit**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Gurgelkraut][herbs-bugleweed-de-id]
- [Steinbeißer][herbs-snowcrystal-petal-de-id]
- [Wasserfinder][herbs-waterfinder-de-id]
- [Windbeutel][herbs-windbag-de-id]

[](){ #potions-potion-of-nest-warmth-de-id }

#### Nestwärme

:   [Insekten][insects-de-id] können auch im Winter rekrutieren.  

*Stufe:* **3**.  
*Wirkung:* **Region**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Eisblume][herbs-ice-begonia-de-id]
- [Grüner Spinnerich][herbs-spider-ivy-de-id]
- [Kakteenschwitz][herbs-peyote-de-id]
- [Spaltwachs][herbs-gapgrowth-de-id]

[](){ #potions-horsepower-potion-de-id }

#### Pferdeglück

:   50 Pferde vermehren sich bis zu vier mal.  

*Stufe:* **3**.  
*Wirkung:* **Region**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Blauer Baumringel][herbs-cobalt-fungus-de-id]
- [Kakteenschwitz][herbs-peyote-de-id]
- [Knotiger Saugwurz][herbs-knotroot-de-id]
- [Sandfäule][herbs-sand-reeker-de-id]

### Stufe 4

[](){ #potions-peasant-love-potion-de-id }

#### Bauernlieb

:   gibt bis zu 1&nbsp;000 Bauern in der Region die zehnfache Chance, sich zu vermehren.  

*Niveau*: **4**.  
*Cible*: **Region**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Alraune][herbs-mandrake-de-id]
- [Blasenmorchel][herbs-bubblemorel-de-id]
- [Elfenlieb][herbs-elvendear-de-id]
- [Schneekristall][herbs-snowcrystal-petal-de-id]
- [Steinbeißer][herbs-snowcrystal-petal-de-id]

[](){ #potions-elixir-of-power-de-id }

#### Elixier der Macht

:   gibt 10 Personen fünffache Trefferpunkte.  

*Stufe:* **4**.  
*Wirkung:* **Einheit**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Blasenmorchel][herbs-bubblemorel-de-id]
- [Drachenblut][dragonblood-de-id]
- [Elfenlieb][herbs-elvendear-de-id]
- [Grüner Spinnerich][herbs-spider-ivy-de-id]
- [Wasserfinder][herbs-waterfinder-de-id]
- [Windbeutel][herbs-windbag-de-id]

[](){ #potions-healing-potion-de-id }

#### Heiltrank

:   eine Person überlebt sonst tödlichen Schaden; pro Person nur einmal pro Woche möglich.  

*Stufe:* **4**.  
*Wirkung:* **Einheit**.  

Zur Zubereitung dieses Tranks benötigen Sie folgende Kräuter:

- [Eisblume][herbs-ice-begonia-de-id]
- [Elfenlieb][herbs-elvendear-de-id]
- [Gurgelkraut][herbs-bugleweed-de-id]
- [Spaltwachs][herbs-gapgrowth-de-id]
- [Windbeutel][herbs-windbag-de-id]

## Tränke – Übersichtstabelle

<div class="sortable" markdown="1">

| Name                                                 |  Stufe  | Wirkung                |
| ---------------------------------------------------- | :-----: | ---------------------- |
| [Trank der Wahrheit][potions-potion-of-truth-de-id]  |    1    | Region                 |
| [Siebenmeilentee][potions-seven-mile-tea-de-id]      |    1    | Einheit                |
| [Goliathwasser][potions-goliath-water-de-id]         |    1    | Einheit                |
| [Wasser des Lebens][potions-water-of-life-de-id]     |    1    | Region                 |
| [Bauernblut][potions-peasant-blood-de-id]            |    2    | Einheit[^1]            |
| [Schaffenstrunk][potions-busybeer-de-id]             |    2    | Einheit                |
| [Wundsalbe][potions-ointment-de-id]                  |    2    | Einheit                |
| [Berserkerblut][potions-berserkers-blood-de-id]      |    3    | Einheit                |
| [Dumpfbackenbrot][potions-duncebun-de-id]            |    3    | (fremde) Einheit[^2]   |
| [Gehirnschmalz][potions-brain-wax-de-id]             |    3    | Einheit                |
| [Pferdeglück][potions-horsepower-potion-de-id]       |    3    | Region                 |
| [Nestwärme][potions-potion-of-nest-warmth-de-id]     |    3    | Region                 |
| [Bauernlieb][potions-peasant-love-potion-de-id]      |    4    | Region                 |
| [Elixier der Macht][potions-elixir-of-power-de-id]   |    4    | Einheit                |
| [Heiltrank][potions-healing-potion-de-id]            |    4    | Einheit                |

</div>

## Kräutermatrix

<div class="sortable" markdown="1">

| Kraut                                           | [SM][potions-seven-mile-tea-de-id]{title="Siebenmeilentee"} | [GW][potions-goliath-water-de-id]{title="Goliathwasser"} | [WL][potions-water-of-life-de-id]{title="Wasser des Lebens"} | [BA][potions-peasant-blood-de-id]{title="Bauernblut"} | [ST][potions-busybeer-de-id]{title="Schaffenstrunk"} | [WS][potions-ointment-de-id]{title="Wundsalbe"} | [BE][potions-berserkers-blood-de-id]{title="Berserkerblut"} | [DB][potions-duncebun-de-id]{title="Dumpfbackenbrot"} | [GS][potions-brain-wax-de-id]{title="Gehirnschmalz"} | [PG][potions-horsepower-potion-de-id]{title="Pferdeglück"} | [NW][potions-potion-of-nest-warmth-de-id]{title="Nestwärme"} | [BL][potions-peasant-love-potion-de-id]{title="Bauernlieb"} | [EM][potions-elixir-of-power-de-id]{title="Elixier der Macht"} | [HT][potions-healing-potion-de-id]{title="Heiltrank"} |
|-------------------------------------------------|-------------------------------------------------------------|----------------------------------------------------------|--------------------------------------------------------------|-------------------------------------------------------|------------------------------------------------------|-------------------------------------------------|-------------------------------------------------------------|-------------------------------------------------------|------------------------------------------------------|------------------------------------------------------------|--------------------------------------------------------------|-------------------------------------------------------------|----------------------------------------------------------------|-------------------------------------------------------|
| [Alraune][herbs-mandrake-de-id]                 |                                                             |                                                          |                                                              |                                                       | :material-check:                                     |                                                 | :material-check:                                            |                                                       |                                                      |                                                            |                                                              | :material-check:                                            |                                                                |                                                       |
| [Blasenmorchel][herbs-bubblemorel-de-id]        |                                                             |                                                          |                                                              |                                                       |                                                      |                                                 |                                                             |                                                       |                                                      |                                                            |                                                              | :material-check:                                            | :material-check:                                               |                                                       |
| [Blauer Baumringel][herbs-cobalt-fungus-de-id]  | :material-check:                                            |                                                          |                                                              | :material-check:                                      |                                                      | :material-check:                                |                                                             |                                                       |                                                      | :material-check:                                           |                                                              |                                                             |                                                                |                                                       |
| [Eisblume][herbs-ice-begonia-de-id]             |                                                             |                                                          |                                                              |                                                       |                                                      |                                                 |                                                             |                                                       |                                                      |                                                            | :material-check:                                             |                                                             |                                                                | :material-check:                                      |
| [Elfenlieb][herbs-elvendear-de-id]              |                                                             |                                                          | :material-check:                                             |                                                       |                                                      |                                                 |                                                             |                                                       |                                                      |                                                            |                                                              | :material-check:                                            | :material-check:                                               | :material-check:                                      |
| [Eulenauge][herbs-owlsgaze-de-id]               |                                                             |                                                          |                                                              |                                                       |                                                      |                                                 |                                                             | :material-check:                                      |                                                      |                                                            |                                                              |                                                             |                                                                |                                                       |
| [Fjordwuchs][herbs-fjord-fungus-de-id]          |                                                             | :material-check:                                         |                                                              | :material-check:                                      |                                                      |                                                 |                                                             | :material-check:                                      |                                                      |                                                            |                                                              |                                                             |                                                                |                                                       |
| [Flachwurz][herbs-flatroot-de-id]               |                                                             |                                                          |                                                              |                                                       |                                                      |                                                 | :material-check:                                            |                                                       |                                                      |                                                            |                                                              |                                                             |                                                                |                                                       |
| [Grüner Spinnerich][herbs-spider-ivy-de-id]     |                                                             |                                                          |                                                              |                                                       |                                                      |                                                 |                                                             | :material-check:                                      |                                                      |                                                            | :material-check:                                             |                                                             | :material-check:                                               |                                                       |
| [Gurgelkraut][herbs-bugleweed-de-id]            |                                                             | :material-check:                                         |                                                              |                                                       |                                                      |                                                 |                                                             |                                                       | :material-check:                                     |                                                            |                                                              |                                                             |                                                                | :material-check:                                      |
| [Höhlenglimm][herbs-cave-lichen-de-id]          |                                                             |                                                          |                                                              | :material-check:                                      |                                                      |                                                 |                                                             | :material-check:                                      |                                                      |                                                            |                                                              |                                                             |                                                                |                                                       |
| [Kakteenschwitz][herbs-peyote-de-id]            |                                                             |                                                          |                                                              |                                                       |                                                      |                                                 |                                                             |                                                       |                                                      | :material-check:                                           | :material-check:                                             |                                                             |                                                                |                                                       |
| [Knotiger Saugwurz][herbs-knotroot-de-id]       |                                                             |                                                          | :material-check:                                             |                                                       |                                                      |                                                 |                                                             |                                                       |                                                      | :material-check:                                           |                                                              |                                                             |                                                                |                                                       |
| [Sandfäule][herbs-sand-reeker-de-id]            |                                                             |                                                          |                                                              |                                                       |                                                      |                                                 | :material-check:                                            |                                                       |                                                      | :material-check:                                           |                                                              |                                                             |                                                                |                                                       |
| [Schneekristall][herbs-snowcrystal-petal-de-id] |                                                             |                                                          |                                                              |                                                       |                                                      |                                                 |                                                             |                                                       |                                                      |                                                            |                                                              | :material-check:                                            |                                                                |                                                       |
| [Spaltwachs][herbs-gapgrowth-de-id]             |                                                             |                                                          |                                                              |                                                       | :material-check:                                     |                                                 |                                                             |                                                       |                                                      |                                                            | :material-check:                                             |                                                             |                                                                | :material-check:                                      |
| [Wasserfinder][herbs-waterfinder-de-id]         |                                                             |                                                          |                                                              |                                                       |                                                      |                                                 |                                                             |                                                       | :material-check:                                     |                                                            |                                                              |                                                             | :material-check:                                               |                                                       |
| [Weißer Wüterich][herbs-white-hemlocks-de-id]   |                                                             |                                                          |                                                              |                                                       |                                                      | :material-check:                                | :material-check:                                            |                                                       |                                                      |                                                            |                                                              |                                                             |                                                                |                                                       |
| [Windbeutel][herbs-windbag-de-id]               | :material-check:                                            |                                                          |                                                              |                                                       |                                                      |                                                 |                                                             |                                                       | :material-check:                                     |                                                            |                                                              |                                                             | :material-check:                                               | :material-check:                                      |
| [Würziger Wagemut][herbs-tangy-temerity-de-id]  |                                                             |                                                          |                                                              |                                                       | :material-check:                                     | :material-check:                                |                                                             |                                                       |                                                      |                                                            |                                                              |                                                             |                                                                |                                                       |
| [Steinbeißer][herbs-snowcrystal-petal-de-id]    |                                                             |                                                          |                                                              |                                                       |                                                      |                                                 |                                                             |                                                       | :material-check:                                     |                                                            |                                                              | :material-check:                                            |                                                                |                                                       |

</div>

Weiterlesen: [Kräuter][herbs-de-id].

[^1]: Wirkt auf die Einheit, aber alle Dämonen der Partei in der Region bedienen sich davon, wenn etwas übrig ist.  
    Es reicht also, eine Einheit (pro Region) damit zu bestücken, solange sie genug Bauernblut für alle Dämonen trinkt.
[^2]: Der Trank wird auf eine andere Einheit mit dem Befehl `BENUTZE Dumpfbackenbrot <einheit-nr>` angewandt.  
    Hierbei ist zu beachten: Ist das [Tarnungstalent][skill-stealth-de-id] des Anwenders kleiner oder gleich [Wahrnehmung][skill-perception-de-id] + 2 des Opfers, so geht die Anwendung fehl.  
    Im Falle dass die Anwendung schief geht, bleibt das [Dumpfbackenbrot][potions-duncebun-de-id] beim Anwender und er bekommt eine Fehlermeldung.

<!-- From [https://kwiki.eressea.de/index.php?title=Tränke&oldid=16967] -->
