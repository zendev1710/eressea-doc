---
# cSpell:locale de
alias: quickstart-de
---

[](){ #quickstart-de-id }

# Schnellstart

Diese Seite enthält das Wichtigste, um deine ersten Wochen in Eressea zu spielen.  
Ein vollständiges Beispiel mit einem echten Report und einer Befehlsdatei findest du unter [Der erste Zug][der-erste-zug].  
Allgemeine Ratschläge stehen in den [Anfängertipps][anfangertipps].

## 1. Anmelden

Schicke eine E-Mail an [eressea-server@kn-bremen.de](mailto:eressea-server@kn-bremen.de) mit dem Betreff `ERESSEA SUB` und deiner gewünschten Rasse (siehe [Rassen][races-de-id]).  
Du erhältst deinen ersten Report mit der Nummer und dem Passwort deiner [Partei][factions-de-id] sowie deiner Starteinheit.

## 2. Den Report lesen

Jede Woche erhältst du zwei Reports mit denselben Daten:

- den **Normalreport** (NR) — eine Textdatei, die du mit jedem Editor lesen kannst;
- den **Computerreport** (CR) — eine Datei, die von Programmen wie [Magellan][magellan-de-id] und [CSMap][csmap-de-id] gelesen werden kann.

Anfänger sollten den Normalreport und einen Texteditor verwenden: Die ersten Befehle umfassen selten mehr als ein Dutzend Zeilen.

## 3. Befehle schreiben

Antworte dem Server mit einer E-Mail mit dem Betreff `ERESSEA <Partei> BEFEHLE` und folgendem Inhalt:

```text
ERESSEA 37wj "dein-passwort"
REGION 0,0
EINHEIT vdko
    BENENNE PARTEI "Der Drachenclan"
    PASSWORT "ein-neues-passwort"
    LERNE Holzfällen
    ARBEITE
```

Eine Einheit kann pro Woche nur **einen langen Befehl** ausführen, aber beliebig viele kurze.  
Siehe [lange und kurze Befehle][armed-de-id] und die [Befehlsliste][kurzbeschreibung].

!!! warning "Achtung"
    Ein [Kampf][krieg] kann eine lange Aktion verhindern, auch wenn du selbst niemanden angegriffen hast: Eine Schlacht in einer Region, die du nicht [bewachst][bef-bewache], blockiert den langen Befehl **aller** angegriffenen Einheiten. Bewache deine Regionen ab der ersten Woche, in der deine Partei angegriffen werden kann.

## 4. Überleben

- **Hunger ist tödlich**: Jede Person benötigt pro Woche 10 Silber für den Unterhalt. Vermeide [Hunger][starvation-de-id] um jeden Preis.
- **Silber verdienen**: [`UNTERHALTE`][bef-unterhalte] und [`TREIBE`][bef-treibe] bringen am schnellsten Silber; setze [`ARBEITE`][bef-arbeite] nur im Notfall ein.
- **Rekrutieren und lernen**: Erstelle Einheiten mit [`MACHE TEMP`][bef-mache] + [`REKRUTIERE`][bef-rekrutiere] + [`LERNE`][bef-lerne].
- **Erkunden**: Schicke Ein-Personen-Einheiten los, um Gebirgs- und Waldregionen (Erz und Holz) zu entdecken.

## 5. Werkzeuge verwenden

- [Magellan][magellan-de-id] liest den CR, stellt ihn übersichtlich dar und hilft beim Erstellen von Befehlen.
- [ECheck][echeck-de-id] prüft Rechtschreibung und Parameterreihenfolge deiner Befehle; der Server führt es bei eingehenden Befehlen automatisch aus.

## Wie geht es weiter?

- [Der erste Zug][der-erste-zug] — ein vollständiges Beispiel mit einem echten Report und einer Befehlsdatei.
- [Anfängertipps][anfangertipps] — was du in den ersten Wochen tun (und vermeiden) solltest.
- [Befehlsreihenfolge][befehlsreihenfolge] — die feste Reihenfolge, in der der Server deine Befehle ausführt.
- [Talente][talente] — wie Lernen und Lehren funktionieren.

[bef-arbeite]: [[bef-arbeite]]
[bef-bewache]: [[bef-bewache]]
[bef-lerne]: [[bef-lerne]]
[bef-mache]: [[bef-mache]]
[bef-rekrutiere]: [[bef-rekrutiere]]
[bef-treibe]: [[bef-treibe]]
[bef-unterhalte]: [[bef-unterhalte]]
