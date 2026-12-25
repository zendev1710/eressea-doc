---
# cSpell:locale de
---

[](){ #races-de-id }

# Rassen

Neben den Menschen gibt es in Eressea noch viele andere Rassen (Parteitypen), unter denen du wählen kannst.
Jede Rasse hat gewisse Vor- und Nachteile, die sich durch [Boni bzw. Mali][bonuses-and-mali-de-id] in einigen Talenten äußern und manchmal gewisse andere spezielle Fähigkeiten; außerdem hat jede Rasse verschiedene [Rekrutierungskosten][skills-modifiers-de-id].
Eine Person wiegt in der Regel 10 Gewichtseinheit (GE) und kann 5,4 GE tragen.
Ausnahmen sind Trolle, Goblins und verschiedene Monster.

Zu Anfang des Spiels musst du dir eine Rasse aussuchen, die du fortan spielen willst.
Diese Rasse wird bei der Anmeldung angegeben und kann danach nicht mehr geändert werden.
Die Auswahl sollte also gut überdacht werden.

Einen schnellen Überblick gibt es in der [Tabelle rassenspezifischer Vor- und Nachteile][skills-modifiers-de-id].

[](){ #demons-de-id }

## Dämonen

Dämonen sind grausam und unberechenbar.
Sie fressen die Bauern der Umgebung und überraschen immer wieder mit neuen Fähigkeiten oder deren Verlust.

!!! warning "Achtung"
    Dämonen sind denkbar ungeeignet für unerfahrene Eressea-Spieler!

- Alle Talente, in denen sie mindestens Talentstufe 1 haben (vor Rassenmalus), verschieben sich mit einer Wahrscheinlichkeit von 25&nbsp;% um bis zu 3 Lernwochen nach oben (mit 60&nbsp;% Chance) oder unten (mit 40&nbsp;% Chance; das Talent steigt oder sinkt also, nicht beides). Die Verschiebung erfolgt nach den langen Befehlen und der Bewegung. Negative Talentwerte entstehen dabei nicht; ein Talent kann nicht unter 0 fallen.
- Dämonen fressen jede Runde Bauern. Ein Bauer ernährt zehn Dämonen, und Dämonen, die keine Nahrung bekommen, verlieren Trefferpunkte und unterliegen der Talenthalbierung nach der normalen [Hungerregel][starvation-de-id].
- [Rekrutierte][recruiting-de-id] Dämonen werden nicht vom Bauernpool abgezogen. Aus spieltechnischen Gründen gilt aber trotzdem das Rekrutierungslimit.
- Gibt man Dämonen mit [`GIB 0`][cmd-give-de-id] an die Bauern, kehren diese in ihre Heimatsphäre zurück, sie werden nicht zu Bauern.
- Dämonen können sich als eine andere Rasse [tarnen][cmd-hide-de-id].
- Im Nahkampf bewirkt jeder Treffer eines Dämons bei einem Gegner eine "1-Personen-Panik": die betroffene Person hat -1 auf ihr Kampftalent.
- Verwundete Dämonen regenerieren sich mit 7,5&nbsp;% ihrer Trefferpunkte.

[](){ #elves-de-id }

## Elfen

Elfen sind ein geradezu magisches Volk. Schwere Arbeiten sind nicht unbedingt ihre Stärke, dafür umso mehr die Magie der Natur und des Verborgenen, sowie ihre Bogenschützen.

- Jeder Elf in der Region (bis zu maximal 1/8 der [Regionskapazität][world-de-id] für Bauern, das entspricht z.B. bis zu 250 Elfen in einem Sumpf) erhöht die Chance eines Baums, in einer Sommer- oder Herbstwoche einen Samen abzuwerfen. Das kann je nach Anzahl der Elfen einen ganz deutlichen Unterschied ausmachen.
- Elfen haben in Wäldern zusätzlich Tarnung und Wahrnehmung +1 und Taktik +2.
- Elfen dürfen sechs (statt fünf) [Magier][magie-de-id] besitzen.
- Elfenmagier regenerieren Aura 25&nbsp;% schneller
- Elfen machen mit Bögen einen Schadenspunkt mehr.
- Nur Elfen können [Elfenbögen][weapons-summary-table-de-id] bauen.

[](){ #goblins-de-id }

## Goblins

Goblins sind alleine klein und schwach; sie verlassen sich lieber auf List oder Überzahl.
Bei ihnen gilt: "Masse statt Klasse."

- Wenn sie mit mindestens zehnfacher Übermacht angreifen, erhalten sie Angriffsbonus von +1 auf ihre Attacken.
- Goblins sind mit 6 GE leichter als andere Rassen, dafür ist aber auch ihre Tragekapazität von 4,4 GE geringer.
- Wenn Goblins mit einem Tarnungstalent von mindestens 4 [klauen][cmd-steal-de-id], bekommen sie mindestens 50 Silber, selbst dann, wenn sie erwischt werden.
- Unbewaffnete Goblins haben nicht den üblichen Malus von -2 auf ihre Verteidigung.
- Verwundete Goblins regenerieren sich mit 10&nbsp;% ihrer Trefferpunkte.

[](){ #halflings-de-id }

## Halblinge

Halblinge sind kleine Gesellen mit haarigen Füßen.
Sie sind gute Händler und verstehen es, die Bauern zu unterhalten.
Sie sind gute Baumeister, Pferde und [Schiffe][ships-de-id] überlassen sie aber lieber anderen.
Der Umgang mit Waffen zählt nicht gerade zu ihren Stärken.

- Halblinge, die in einem Kampf versuchen zu [fliehen][fleeing-de-id], haben dabei eine Grundchance von 50&nbsp;% (alle anderen Rassen 25&nbsp;%).
  Die maximale Chance ist bei ihnen 90&nbsp;% (sonst 75&nbsp;%, siehe [`KÄMPFE FLIEHE`][cmd-combat-de-id]).
- Halblinge haben einen Angriffs- und Schadens-Bonus von je +5 im Kampf gegen [Drachen][known-dragons-de-id].
- Halblinge nehmen durch Hungern mehr Schaden als andere Rassen. (Zwischen 8 und 17 Punkten (1d10+7) Schaden.)

[](){ #insects-de-id }

## Insekten

Insekten leben in einem streng organisiertem Staat. Sie hassen die Kälte und fühlen sich in feuchten oder heißen Gegenden am wohlsten. Ihr harter Panzer schützt sie vor so manchen Übergriffen.

Insekten sind nicht sehr geeignet für unerfahrene Eressea-Spieler!

- Insekten mögen Wärme und Feuchtigkeit und hassen die Kälte: In Wüsten und Sümpfen haben sie +1 auf alle Talente, in denen sie wenigstens Talent 1 haben, in Gebirgen und Gletschern -1.
- Insekten können Gletscher nicht betreten und dort auch nicht rekrutiert werden, es ist ihnen zu kalt. Insekten, welche trotzdem in einen Gletscher gelangen, verlieren Trefferpunkte und unterliegen der Talenthalbierung nach der normalen [Hungerregel][starvation-de-id].
- Insekten können in den Wintermonaten Herdfeuer, Eiswind und Schneebann nur in Wüsten rekrutieren. Es kann allerdings durch [Alchemie][alchemy-de-id] ein [Trank][potions-de-id] (Nestwärme) hergestellt werden, der die Rekrutierung in anderem Terrain möglich macht.
- Insekten sind automatisch durch ihren Chitinpanzer geschützt. Diese Rüstung wirkt zur Hälfte additiv zu einer Rüstung, die Insekten tragen (siehe [hier][races-and-their-characteristics-de-id]).
- Insekten bekommen einen [Taktik][skill-tactics-de-id]-Bonus, wenn sie in Massen auftreten. Ein Insektentaktiker bekommt einen Bonus von (log<sub>10</sub> (Anzahl der Kämpfer in seinem Heer)) - 1 auf Taktik. Das kann bei sehr wenigen Kämpfern auch einen Malus ergeben! Außerdem sind Einheiten aus verschiedenen [Gruppen][cmd-group-de-id] in der Regel in verschiedenen Heeren!
- Insekten können in Wüsten und Sümpfen auch ohne Burgen [handeln][silver-trade-de-id].

[](){ #cats-de-id }

## Katzen

Die Katzen zählen kaum zu den Handwerkern. Ihre feinen Sinne und ihre Geschmeidigkeit helfen jedoch bei einigen Dingen, die andere erst mühsam erlernen müssen.

- "Sieben Leben": Katzen überleben einen ansonsten tödlichen Treffer mit 1/7 Wahrscheinlichkeit; sie haben dann wieder volle Trefferpunkte.
- Katzen benutzen keine Plattenpanzer.
- Ihre Gewandtheit verleiht Katzen einen Bonus von +1 auf Verteidigung

[](){ #aquarians-de-id }

## Meermenschen

Meermenschen sind im Wasser zu Hause, im Gebirge fühlen sie sich dagegen unwohl. Schiffe bauen und bedienen sie so leicht, als seien es Bauklötzchen, während ihnen andere Arbeiten nicht ganz so leicht fallen.

- Alle Schiffe mit Meermenschen-Kapitän einer Meermenschen-Partei können sich ein Feld weiter [bewegen][movement-de-id].
- Meermenschen können auch auf Schiffen [lange Befehle][orders-de-id] ausführen. Achtung, dies hat einige implizite Folgen: Meermenschen können sich z.B. von einer an eine Landregion angrenzende Ozeanregion auf die Landregion begeben, siehe [Anschwimmen][swimming-de-id].
- Bis zu 100 Meermenschen pro Ozeanfeld können auf hoher See mit dem Befehl [`ARBEITE`][cmd-work-de-id] je 10 Silber verdienen.

[](){ #humans-de-id }

## Menschen

Menschen können alles ein bisschen, nichts so richtig schlecht aber auch nichts so richtig gut. Deshalb können sie die Schwächen ihrer Verbündeten oft ausgleichen und sind überall zu finden.

- Eine Menschenpartei kann einige Personen anderer Rassen haben, so genannte *Migranten*. Ein Mischen von verschiedenen Rassen in einer Einheit ist aber nicht möglich. Diese Personen kann die Partei nicht selber rekrutieren, sondern muss sie sich von anderen Parteien der entsprechenden Rassen [geben lassen][cmd-give-de-id]. Es gibt keine Migranten mit [teuren Talenten][skills-de-id], also Magie, Alchemie, Kräuterkunde, Spionage und Taktik.

Die Anzahl der Migranten errechnet sich als:

<!-- cspell:disable -->
:   $$
    \text{Die Anzahl der Migranten} = 20 \times \log_{10}\!\left(\frac{\text{Parteigröße}}{50}\right)
    $$
<!-- cspell:enable -->

Hat man durch eine Katastrophe oder Kampf plötzlich zu viele Migranten, werden diese nicht entfernt, man kann nur keine neuen mehr aufnehmen.
Die Maximalzahl an Migranten wird im Report angezeigt und ist für größere Parteien fast identisch zur Zahl der [Helden][cmd-promote-de-id].
Die folgende Tabelle enthält einige Beispiele:

*Anzahl der Migranten nach Parteigröße.*

| Parteigröße | 1 | 60 | 80 | 160 | 500 | 1&nbsp;000 | 5&nbsp;000 | 50&nbsp;000 | 500&nbsp;000 | 5&nbsp;000&nbsp;000 |
|-------------|:-:|:--:|:--:|:---:|:---:|:----------:|:----------:|:-----------:|:------------:|:-------------------:|
| Migranten   | 0 | 1  | 4  | 10  | 20  |     26     |     40     |     60      |      80      |         100         |

??? tip "Berechnung der Anzahl der Migranten"
    <div class="md-typeset" style="margin-top: 1em;">
        <label for="races-compute-migrants-input" class="md-input-label">Parteigröße:</label>
        <input id="races-compute-migrants-input" type="number" class="md-input" placeholder="nombre de personnnes">
        <button id="races-compute-migrants-btn" class="md-button md-button--primary" style="margin-top: 0.5em;">Berechnen</button>
        <p style="margin-top: 1em;">Anzahl der Migranten: <strong id="races-compute-migrants-result">---</strong></p>
    </div>

[](){ #orcs-de-id }

## Orks

Orks sind ein recht kämpferisches Volk; schon in der Kindergrube wissen sie mit einer Waffe umzugehen. Kontakte zu anderen Völkern haben sie am liebsten mit dreifacher Übermacht.

- Neu rekrutierte Orks starten mit je Talentstufe 1 in Hiebwaffen und Stangenwaffen.
- Orks verdienen mit [`ARBEITE`][cmd-work-de-id] weniger als andere Rassen.
- Rekrutierte Orks werden - ähnlich dem zwergischen Eisenbonus - nur zu 50&nbsp;% von den Regionsbauern abgezogen. Ein rekrutierter Ork wird deshalb nur zur Hälfte vom Rekrutierungslimit der Region abgezogen. Es wird aufgerundet.
- Analog gilt: Gibt man Orks mit [`GIB 0`][cmd-give-de-id] an die Bauern, so werden sie nur zur Hälfte zu den Bauern addiert. Hierbei wird allerdings abgerundet.
- Unbewaffnete Orks kämpfen im Nahkampf nicht wie andere Rassen mit -2, sondern mit (bestes Nahkampftalent - 3). Zum Steuereintreiben benötigen sie trotzdem Waffen.
- Orks sind langsame Denker und lernen generell alle Nicht-Waffentalente etwas langsamer als andere Rassen.

[](){ #trolls-de-id }

## Trolle

Trolle stapfen wandelnden Felsbrocken gleich unübersehbar durch die Lande. Mit Steinen können sie mit ihren riesigen Kräften perfekt umgehen, dafür aber umso weniger mit Pferden, und auch das Schwimmen ist nicht ihre Meisterdisziplin.

- Trolle sind stark und können doppelt soviel tragen wie andere (10,8 GE), wiegen aber auch doppelt soviel (20 GE).
- Es gibt keine Troll-Kavallerie, d.h. Trolle erhalten keinen Pferdebonus. Auf den Warentransport und die Bewegungsgeschwindigkeit berittener Trolle hat das keine Auswirkungen.
- Von Trollen [abgebaute Steine][about-mining-de-id] werden nur zu 75&nbsp;% vom "Regionsvorrat" abgezogen. Dieser Effekt ist kumulativ zu einem [Steinbruch][buildings-quarry-de-id].
- Gegen Trolle hat Kavallerie nur einen Bonus von +1.
- Trolle sind als einzige Rasse dazu in der Lage, Wagen ohne Pferde zu benutzen. Je vier Trolle können einen Wagen ziehen, sich allerdings auch nur eine Region (ohne Straße) bewegen. Genauer wird das beim Befehl [`FAHRE`][cmd-ride-de-id] erklärt.
- Unbewaffnete Trolle machen 2 bis 6 Trefferpunkte Schaden.
- Verwundete Trolle regenerieren sich mit 7,5&nbsp;% ihrer Trefferpunkte.

[](){ #dwarves-de-id }

## Zwerge

Zwerge leben in den Bergen.
Ihre Schmiedekünste sind viel gerühmt, ihre Bauten weltbekannt.
Magie ist ihnen ein Gräuel, Pferde nicht ganz geheuer und auch das Wasser ist nicht gerade ihr Element.

- Von Zwergen abgebautes Eisen wird nur zu 60&nbsp;% vom "Regionsvorrat" abgezogen. Dieser Effekt ist kumulativ zu einem Bergwerk (siehe [hier][buildings-mine-de-id] und [hier][about-mining-de-id]).
- Zwerge haben im Gebirge in Gletschern und in Eisbergen +1 auf [Taktik][skill-tactics-de-id].
- [Zwergenmagier][magie-de-id] regenerieren Aura 50&nbsp;% langsamer.

Weiterlesen: [Talentmodifikatoren][skills-modifiers-de-id].

<!-- From [https://wiki.eressea.de/index.php?title=Rassen&oldid=16044] -->
