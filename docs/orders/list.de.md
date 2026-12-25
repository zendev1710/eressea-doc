---
# cSpell:locale de
---

[](){ #list-of-orders-de-id }

# Kurzbeschreibung

Unter `K`/`L` ist vermerkt, ob der [befehl][orders-de-id] ein [kurzer][short-and-long-orders-de-id] oder [langer][short-and-long-orders-de-id] Befehl ist.
Eine Einheit kann pro Runde nur einen langen Befehl ausführen, aber beliebig viele kurze.

`PL` bezeichnet einen [pseudolangen Befehl][orders-de-id], der einer Einheit mehrfach gegeben werden kann.
Allerdings kann kein weiterer anderer langer Befehl ausgeführt werden.
Näheres dazu ist auf der Seite des jeweiligen Befehls nachzulesen.

Kurzliste der Befehle.  

<!-- A link containing brackets (e.g. [BEWACHE \[NICHT\]) cannot be used as a reference link -->
<!-- instead, replace by HTML escape codes (e.g. [BEWACHE &#91;NICHT&#93;) or use inline link [...](<link>) -->

<div class="sortable" markdown="1">

| Befehl                                                                      | Beschreibung                                           | K/L    |
|-----------------------------------------------------------------------------|--------------------------------------------------------|--------|
| [//][cmd-comment-with-slashes-de-id]                                        | bleibender Kommentar                                   | K      |
| [ARBEITE][cmd-work-de-id]                                                   | verdient 10 Silber oder mehr                           | L      |
| [ATTACKIERE einheit-nr][cmd-attack-de-id]                                   | greift die Einheit an                                  | PL[^1] |
| [BANNER "text"][cmd-banner-de-id]                                           | setzt Text für Adressliste                             | K      |
| [BEANSPRUCHE anzahl gegenstand][cmd-claim-de-id]                            | holt Gegenstände aus Parteipool                        | K      |
| [BEFOERDERE][cmd-promote-de-id]                                             | macht Einheit zu Helden                                | K      |
| [BEKLAUE einheit-nr][cmd-steal-de-id]                                       | klaut 50 Silber oder mehr                              | L      |
| [BENENNE EINHEIT "name"][cmd-name-de-id]                                    | benennt Objekte                                        | K      |
| [BENENNE PARTEI "name"][cmd-name-de-id]                                     |                                                        | K      |
| [BENENNE GEBÄUDE "name"][cmd-name-de-id]                                    |                                                        | K      |
| [BENENNE SCHIFF "name"][cmd-name-de-id]                                     |                                                        | K      |
| [BENENNE REGION "name"][cmd-name-de-id]                                     |                                                        | K      |
| [BENENNE FREMDE EINHEIT einheit "name"][cmd-name-de-id]                     | benennt fremde und unbenannte Objekte                  | K      |
| [BENENNE FREMDES SCHIFF schiff "name"][cmd-name-de-id]                      |                                                        | K      |
| [BENENNE FREMDES GEBÄUDE gebäude "name"][cmd-name-de-id]                    |                                                        | K      |
| [BENENNE FREMDE PARTEI partei "name"][cmd-name-de-id]                       |                                                        | K      |
| [BENUTZE &#91;anzahl&#93; trank][cmd-use-de-id]                             | benutzt alchemistischen Trank                          | K      |
| [BESCHREIBE EINHEIT "text"][cmd-describe-de-id]                             | beschreibt Objekte                                     | K      |
| [BESCHREIBE PRIVAT "text"][cmd-describe-de-id]                              |                                                        | K      |
| [BESCHREIBE GEBÄUDE "text"][cmd-describe-de-id]                             |                                                        | K      |
| [BESCHREIBE SCHIFF "text"][cmd-describe-de-id]                              |                                                        | K      |
| [BESCHREIBE REGION "text"][cmd-describe-de-id]                              |                                                        | K      |
| [BETRETE GEBÄUDE gebäude-nr][cmd-enter-de-id]                               | betritt Gebäude                                        | K      |
| [BETRETE SCHIFF schiff-nr][cmd-enter-de-id]                                 | betritt Schiffe                                        | K      |
| [BEWACHE &#91;NICHT&#93;][cmd-guard-de-id]                                  | bewacht die Region                                     | K      |
| [BEZAHLE NICHT \[gebäude-nr\]][cmd-pay-not-de-id]                           | bezahlt den Unterhalt für ein Gebäude nicht            | K      |
| [BOTSCHAFT REGION "text"][cmd-message-de-id]                                | versendet Botschaften                                  | K      |
| [BOTSCHAFT SCHIFF schiff-nr "text"][cmd-message-de-id]                      | versendet Botschaften                                  | K      |
| [BOTSCHAFT GEBÄUDE gebäude-nr "text"][cmd-message-de-id]                    | versendet Botschaften                                  | K      |
| [BOTSCHAFT EINHEIT einh-nr "text"][cmd-message-de-id]                       |                                                        | K      |
| [BOTSCHAFT PARTEI partei-nr "text"][cmd-message-de-id]                      |                                                        | K      |
| [DEFAULT "befehl"][cmd-default-de-id]                                       | setzt Default-Befehl für die nächste Runde.            | K      |
| [EINHEIT einheit-nr][cmd-unit-de-id]                                        | beginnt Befehle für eine Einheit                       | K      |
| [EMAIL email@adresse][cmd-email-de-id]                                      | setzt die E-Mail-Adresse                               | K      |
| [ENDE][cmd-end-de-id]                                                       | beendet MACHE TEMP                                     | K      |
| [ERESSEA partei-nr "passwort"][cmd-eressea-de-id]                           | beginnt Befehle für Partei                             | K      |
| [FAHRE einheit-nr][cmd-ride-de-id]                                          | sich transportieren lassen                             | L      |
| [FOLGE EINHEIT einheit-nr][cmd-follow-de-id]                                | folgt einer Einheit                                    | PL[^2] |
| [FOLGE SCHIFF schiff-nr][cmd-follow-de-id]                                  | folgt einem Schiff                                     | PL[^2] |
| [FORSCHE KRÄUTER][cmd-research-de-id]                                       | sucht Kräuter                                          | L      |
| [GIB einheit-nr KRÄUTER][cmd-give-de-id]                                    | gibt einer Einheit alle Kräuter                        | K      |
| [GIB einheit-nr KOMMANDO][cmd-give-de-id]                                   | übergibt Kommando über Schiff/Gebäude                  | K      |
| [GIB einheit-nr EINHEIT][cmd-give-de-id]                                    | übergibt Einheit an fremde Partei                      | K      |
| [GIB einheit-nr \[JE\] anzahl PERSONEN][cmd-give-de-id]                     | übergibt Personen                                      | K      |
| [GIB einheit-nr \[JE\] anzahl SCHIFF][cmd-give-de-id]                       | übergibt SCHIFF zur Bildung von Konvois                | K      |
| [GIB einheit-nr \[JE\] anzahl SILBER][cmd-give-de-id]                       | übergibt Silber                                        | K      |
| [GIB einheit-nr \[JE\] anzahl gegenstand][cmd-give-de-id]                   | übergibt Gegenstände                                   | K      |
| [GIB 0 anzahl SILBER][cmd-give-de-id]                                       | gibt Gegenstände an die Bauern                         | K      |
| [GIB 0 anzahl PERSONEN][cmd-give-de-id]                                     |                                                        | K      |
| [GIB 0 anzahl gegenstand][cmd-give-de-id]                                   |                                                        | K      |
| [GRUPPE \["name"\]][cmd-group-de-id]                                        | Gruppieren von Einheiten                               | K      |
| [HELFE partei-nr ALLES \[NICHT\]][cmd-help-de-id]                           | setzt / löscht einseitige Allianz                      | K      |
| [HELFE partei-nr GIB \[NICHT\]][cmd-help-de-id]                             |                                                        | K      |
| [HELFE partei-nr KÄMPFE \[NICHT\]][cmd-help-de-id]                          |                                                        | K      |
| [HELFE partei-nr BEWACHE \[NICHT\]][cmd-help-de-id]                         |                                                        | K      |
| [HELFE partei-nr SILBER \[NICHT\]][cmd-help-de-id]                          |                                                        | K      |
| [HELFE partei-nr PARTEITARNUNG \[NICHT\]][cmd-help-de-id]                   |                                                        | K      |
| [KÄMPFE][cmd-combat-de-id]                                                  | setzt Verhalten im Kampf                               | K      |
| [KÄMPFE AGGRESSIV][cmd-combat-de-id]                                        |                                                        | K      |
| [KÄMPFE DEFENSIV][cmd-combat-de-id]                                         |                                                        | K      |
| [KÄMPFE FLIEHE][cmd-combat-de-id]                                           |                                                        | K      |
| [KÄMPFE HELFE \[NICHT\]][cmd-combat-de-id]                                  | der Einheit wird im Kampf \[nicht\] geholfen           | K      |
| [KÄMPFE HINTEN][cmd-combat-de-id]                                           |                                                        | K      |
| [KÄMPFE NICHT][cmd-combat-de-id]                                            |                                                        | K      |
| [KAMPFZAUBER \[STUFE n\] "zauberspruch" \[NICHT\]][cmd-combatspell-de-id]   | setzt Zauber für Kämpfe                                | K      |
| [KAUFE anzahl luxusgut][cmd-buy-de-id]                                      | kaufe Luxusgüter                                       | PL[^3] |
| [KONTAKTIERE einheit-nr][cmd-contact-de-id]                                 | kontaktiere fremde Einheiten                           | K      |
| [LEHRE einheit-nr \[einheit-nr etc.\]][cmd-teach-de-id]                     | lehre Einheiten                                        | L      |
| [LERNE talent][cmd-learn-de-id]                                             | Talent lernen                                          | L      |
| [LERNE AUTO talent][cmd-learn-auto-de-id]                                   | Talent lernen oder lehren                              | L      |
| [LOCALE en/de][cmd-locale-de-id]                                            | zeigt die Sprache der Befehle an                       | K      |
| [MACHE TEMP unit-alias-nr \["name"\]][cmd-make-de-id]                       | erschaffe neue Einheit                                 | K      |
| [MACHE \[stufe\] gebäude-typ \[gebäude-nr\]][cmd-make-de-id]                | erweitere oder baue neues Gebäude                      | L      |
| [MACHE \[stufe\] schiffstyp][cmd-make-de-id]                                | baue neue Schiffe                                      | L      |
| [MACHE \[stufe\] SCHIFF \[schiff-nr\]][cmd-make-de-id]                      | baue weiter am Schiff                                  | L      |
| [MACHE TEMP][cmd-make-de-id]                                                | baue weiter an Gebäude/Schiff                          | L      |
| [MACHE \[stufe\] STRASSE richtung][cmd-make-de-id]                          | baue Straßen                                           | L      |
| [MACHE \[anzahl\] KRÄUTER][cmd-make-de-id]                                  | suche Kräuter der Region                               | L      |
| [MACHE \[anzahl\] trank][cmd-make-de-id]                                    | mache einen alchemistischen Trank                      | L      |
| [MACHE \[anzahl\] gegenstand][cmd-make-de-id]                               | mache einen Gegenstand oder baue Rohstoffe ab          | L      |
| [NACH richtung \[richtung etc.\]][cmd-make-de-id]                           | reisen                                                 | L      |
| [NÄCHSTER][cmd-next-de-id]                                                  | beendet Befehle                                        | K      |
| [NUMMER EINHEIT \[neue\_nr\]][cmd-number-de-id]                             | vergibt neue Nummer                                    | K      |
| [NUMMER GEBÄUDE \[neue\_nr\]][cmd-number-de-id]                             |                                                        | K      |
| [NUMMER PARTEI \[neue\_nr\]][cmd-number-de-id]                              |                                                        | K      |
| [NUMMER SCHIFF \[neue\_nr\]][cmd-number-de-id]                              |                                                        | K      |
| [OPTION AUSWERTUNG \[NICHT\]][cmd-option-de-id]                             | verschiedene Einstellungen                             | K      |
| [OPTION COMPUTER \[NICHT\]][cmd-option-de-id]                               |                                                        | K      |
| [OPTION ZIPPED \[NICHT\]][cmd-option-de-id]                                 |                                                        | K      |
| [OPTION BZIP2 \[NICHT\]][cmd-option-de-id]                                  |                                                        | K      |
| [OPTION SILBERPOOL \[NICHT\]][cmd-option-de-id]                             |                                                        | K      |
| [OPTION MATERIALPOOL \[NICHT\]][cmd-option-de-id]                           |                                                        | K      |
| [OPTION ADRESSEN \[NICHT\]][cmd-option-de-id]                               |                                                        | K      |
| [OPTION ZUGVORLAGE \[NICHT\]][cmd-option-de-id]                             |                                                        | K      |
| [OPTION STATISTIK \[NICHT\]][cmd-option-de-id]                              |                                                        | K      |
| [OPTION TALENTVERSCHIEBUNG \[NICHT\]][cmd-option-de-id]                     |                                                        | K      |
| [OPTION PUNKTE \[NICHT\]][cmd-option-de-id]                                 |                                                        | K      |
| [PASSWORT "neues-passwort"][cmd-password-de-id]                             | setzt neues Passwort                                   | K      |
| [PFLANZE \[anzahl\] KRÄUTER][cmd-plant-de-id]                               | pflanzt Kräuter                                        | L      |
| [PFLANZE \[anzahl\] BÄUME][cmd-plant-de-id]                                 | pflanzt Samen                                          | L      |
| [PFLANZE \[anzahl\] MALLORNSAMEN][cmd-plant-de-id]                          | pflanzt Samen                                          | L      |
| [PFLANZE \[anzahl\] SAMEN][cmd-plant-de-id]                                 | pflanzt Samen                                          | L      |
| [PIRATERIE \[partei\_1\] \[partei\_2\] \[...\]][cmd-piracy-de-id]           | Piraterie setzen                                       | L      |
| [PRÄFIX \[präfix\]][cmd-prefix-de-id]                                       | gibt der Rassenbezeichnung ein Präfix                  | K      |
| [REGION x,y][cmd-region-de-id]                                              | keine Funktion (nur für Tools)                         | K      |
| [REKRUTIERE anzahl][cmd-recruit-de-id]                                      | rekrutiert weitere Personen                            | K      |
| [RESERVIERE anzahl "gegenstand"][cmd-reserve-de-id]                         | Gegenstände reservieren                                | K      |
| [RESERVIERE anzahl SILBER][cmd-reserve-de-id]                               | Silber reservieren                                     | K      |
| [ROUTE richtung \[richtung etc.\]][cmd-route-de-id]                         | reisen                                                 | L      |
| [SORTIERE VOR einheit-nr][cmd-sort-de-id]                                   | Einheit in Report sortieren                            | K      |
| [SORTIERE HINTER einheit-nr][cmd-sort-de-id]                                |                                                        | K      |
| [SPIONIERE einheit-nr][cmd-spy-de-id]                                       | Einheit ausspionieren                                  | L      |
| [SPRACHE en/de][cmd-language-de-id]                                         | ändert die Sprache der Partei                          | K      |
| [STIRB "passwort" \[PARTEI partei-nr\]][cmd-quit-de-id]                     | aus dem Spiel ausscheiden                              | K      |
| [TARNE \[stufe\]][cmd-hide-de-id]                                           | Tarnstufe setzen                                       | K      |
| [TARNE rasse][cmd-hide-de-id]                                               | Dämonen: als andere Rasse tarnen                       | K      |
| [TARNE PARTEI \[NICHT\]][cmd-hide-de-id]                                    | Parteizugehörigkeit verbergen (als "anonym" getarnt)   | K      |
| [TARNE PARTEI NUMMER nummer][cmd-hide-de-id]                                | Parteizugehörigkeit tarnen (als andere Partei getarnt) | K      |
| [TRANSPORTIERE einheit-nr][cmd-carry-de-id]                                 | andere Einheiten mitnehmen                             | K      |
| [TREIBE \[betrag\]][cmd-tax-de-id]                                          | Steuern eintreiben                                     | L      |
| [UNTERHALTE \[betrag\]][cmd-entertain-de-id]                                | verdient 20 oder mehr Silber                           | L      |
| [URSPRUNG x y][cmd-origin-de-id]                                            | setzt den Koordinaten-Ursprung                         | K      |
| [VERGISS talent][cmd-forget-de-id]                                          | vergisst das Talent                                    | K      |
| [VERKAUFE anzahl luxusgut][cmd-sell-de-id]                                  | verkauft Luxusgüter                                    | PL[^3] |
| [VERKAUFE ALLES luxusgut][cmd-sell-de-id]                                   |                                                        |        |
| [VERLASSE][cmd-leave-de-id]                                                 | Schiff oder Gebäude verlassen                          | K      |
| [ZAUBERE \[REGION x y\] \[STUFE n\] "zauberspruch" \[...\]][cmd-cast-de-id] | Zaubern                                                | PL[^4] |
| [ZEIGE ALLE ZAUBER][cmd-show-de-id]                                         | zeigt Beschreibung aller bekannten Zauber              | K      |
| [ZEIGE ALLE TRÄNKE][cmd-show-de-id]                                         | zeigt Beschreibung aller bekannten Tränke              | K      |
| [ZEIGE "Gegenstand"][cmd-show-de-id]                                        | zeigt Beschreibung eines Gegenstands                   | K      |
| [ZEIGE "Trank"][cmd-show-de-id]                                             | zeigt Beschreibung des Tranks                          | K      |
| [ZEIGE "Zauberspruch"][cmd-show-de-id]                                      | zeigt Beschreibung des Zaubers                         | K      |
| [ZEIGE "Rasse"][cmd-show-de-id]                                             | zeigt Beschreibung der Rasse der Einheit               | K      |
| [ZERSTÖRE \[stufen\]][cmd-destroy-de-id]                                    | Gebäude oder Schiff verkleinern                        | L      |
| [ZERSTÖRE \[stufen\] STRASSE richtung][cmd-destroy-de-id]                   | Straße einreißen                                       | L      |
| [ZÜCHTE PFERDE][cmd-group-de-id]                                            | Pferde züchten - nur in Pferdezucht                    | L      |

</div>

[^1]: der Befehl ist nicht immer lang, siehe [Kampfende][end-of-battle-de-id]  
[^2]: bewegt sich die verfolgte Einheit nicht, kann stattdessen ein anderer langer Befehl ausgeführt werden  
[^3]: ein KAUFE- und mehrere VERKAUFE-Befehle können kombiniert werden  
[^4]: eine Einheit kann mehrere Zauber ausführen  

## Siehe auch

- [Befehle][orders-de-id]
- [Befehlsreihenfolge][orders-sequence-de-id]

Weiterlesen: [Der erste Zug][first-round-de-id].

<!-- From [https://wiki.eressea.de/index.php?title=Kurzbeschreibung&oldid=16741] -->
