---
# cSpell:locale de
alias: burgen
---

[](){ #castles-de-id }

# Burgen

Burgen erhöhen den Verdienst der Bauern, sie ermöglichen den Handel mit Luxusgütern und schließlich bieten sie ihren Insassen Schutz bei Angriffen.  
Außerdem verringern sie die Wahrscheinlichkeit, dass [Pest][plague-de-id] auftritt.  

Burgen werden mit dem Befehl [MACHE BURG][cmd-make-de-id] aus Steinen gebaut.  
Ab welcher Größe eine Burg in eine neue Kategorie aufsteigt, steht in der Tabelle weiter unten.  
Je größer die Burg, um so schwieriger ist sie zu erweitern.  
Um an einer Burg weiterzubauen, braucht man mindestens das angegebene Talent Burgenbau.  
Eine Einheit kann Gesamttalent / Mindesttalent Steine pro Runde verbauen;  
du kannst also mit einer hinreichend guten Einheit und genug Steinen problemlos in einer Woche einen Turm bauen.  

Burgen haben auch Nummern, die in Befehlen gebraucht werden.  
Hier ein Beispiel für eine Burg.  

```text
Großer Tempel der goldäugigen Katze (katz), Größe 700, Burg; Weiß glänzt
der Tempel in der Sonne, eingerahmt vom zarten Grün der Bäume des Parks.
Weithin sichtbar ist der schlanke Turm, der sich hoch über die Stadt
erhebt. Nördlich des Tempels erstreckt sich die Stadt Xontormia entlang
des Whyren, der in der Nähe des Hafens von einer gigantisch hohen und
langen Brücke überspannt wird.
```

Einheiten in Burgen werden von dieser geschützt, und zwar wird pro Größeneinheit der Burg eine Person geschützt.  
Nur die geschützten Personen profitieren bei einem Überfall vom Bonus, den eine Burg den Insassen verleiht (weiteres hierzu siehe Kapitel [Krieg][war-de-id], insbesondere die Liste der [Boni und Mali][bonuses-and-mali-de-id]).  
Jeder Größenpunkt der Burg benötigt einen Stein.  

Eine größere Burg verbessert die Versorgung der Bevölkerung: Alle Arbeiter und Bauern profitieren beim Arbeiten von einem Bonus, der davon abhängt, wie groß die größte Burg in einer Region ist (siehe auch [Übersichtstabelle][castles-summary-table-de-id]), außerdem bekommt die Besitzereinheit der größten Burg einen Anteil von den Erlösen der Verkäufe anderer Spieler.

## Burgtypen

[](){ #castles-foundation-de-id }

### Grundmauern

[](){ #castles-tradepost-de-id }

### Handelsposten

[](){ #castles-fortification-de-id }

### Befestigung

[](){ #castles-tower-de-id }

### Turm

[](){ #castles-stronghold-de-id }

### Burg

[](){ #castles-fortress-de-id }

### Festung

[](){ #castles-citadel-de-id }

### Zitadelle

## Beispiele

- Die Einheit "Thors Baumeister", die aus 20 Leuten besteht, welche mit dem Burgenbautalent 1 arbeiten und 100 Steine haben, verfügt aufgrund ihrer Talentstufe und der Personenzahl über 20 Produktionspunkte, mit denen, abhängig vom nötigen Mindesttalent, unterschiedlich viele Steine verbaut werden können.
- Wenn diese Einheit beginnt, eine neue Burg zu errichten, kann sie in der ersten Runde 10 Steine verbauen: für Grundmauern und Handelsposten liegt das Mindesttalent bei 1; um einen Stein zu verbauen, wird ein Produktionspunkt benötigt, die Einheit baut also erstmal den Handelsposten bis zur Größe 10 aus, womit das Gebäude zur Befestigung wird.
  Nun sind noch 10 Produktionspunkte übrig, aufgrund des nun nötigen Mindestbautalents von 2 für Befestigungen verfallen diese jedoch.
- Hat die Einheit ein Burgenbautalent der Stufe 2, beginnt sie mit 40 Produktionspunkten, von denen wieder 10 für den Ausbau des Handelspostens zur Befestigung benötigt werden.
  Jetzt kann sie aber die verbleibenden 30 Produktionspunkte für den Ausbau der Befestigung noch in der gleichen Runde nutzen.
  Allerdings bedeutet ein Mindesttalent von 2 auch, dass pro Stein 2 Produktionspunkte aufzuwenden sind.
  Somit wächst die Befestigung um 15 Steine und insgesamt entsteht in einer Runde eine Befestigung der Größe 25.
- Mit dem Talentwert 2 werden die Baumeister innerhalb von weiteren 2 Runden die Befestigung bis zur Größe 50 ausbauen, wodurch ein Turm entsteht, den sie wegen des damit notwendigen Mindesttalentwerts von 3 nicht erweitern können.

[](){ #castles-summary-table-de-id }

## Übersicht

Burgenbau - Baumaterial, Mindesttalent, Bonus und Erlösanteil

<div class="sortable" markdown="1">

| Typ           |         Sz | Burgenbau | Silberbonus | Erlösanteil | Verteidigungsbonus |
|---------------|-----------:|:---------:|:-----------:|------------:|-------------------:|
| Grundmauern   |          1 |    T1     |      -      |           - |                  - |
| Handelsposten |          2 |    T1     |      -      |    6&nbsp;% |                  - |
| Befestigung   |         10 |    T2     |    +1 S     |   12&nbsp;% |                 +1 |
| Turm          |         50 |    T3     |    +2 S     |   18&nbsp;% |                 +2 |
| Burg          |        250 |    T4     |    +3 S     |   24&nbsp;% |                 +3 |
| Festung       | 1&nbsp;250 |    T5     |    +4 S     |   30&nbsp;% |                 +4 |
| Zitadelle     | 6&nbsp;250 |    T6     |    +5 S     |   36&nbsp;% |                 +5 |

</div>

## Siehe auch

- [Andere Gebäude][other-buildings-de-id]
- [Gebäude][buildings-de-id]
- [Boni und Mali][bonuses-and-mali-de-id]
- [Einnahmen][income-de-id]

Weiterlesen: [Andere Gebäude][other-buildings-de-id].

<!-- From [https://wiki.eressea.de/index.php?title=Burg&oldid=17012] -->
