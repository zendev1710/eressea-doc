---
# cSpell:locale de
alias: befehlsreihenfolge
---

[](){ #orders-sequence-de-id }

# Befehlsreihenfolge

Die Befehle von Eressea werden in einer festen Reihenfolge ausgewertet. Befehle, die unter der selben Nummer stehen, werden zur gleichen Zeit ausgeführt oder die Reihenfolge spielt keine Rolle.

1. neue Default-Befehle werden gesetzt
2. [`GRUPPE`][cmd-group-de-id], [`MACHE TEMP`][cmd-make-de-id]
3. [`BENENNE`][cmd-name-de-id], [`BESCHREIBE`][cmd-describe-de-id], [`BEWACHE NICHT`][cmd-guard-de-id], [`HELFE`][cmd-help-de-id], [`KÄMPFE`][cmd-combat-de-id], [`KAMPFZAUBER`][cmd-combatspell-de-id], [`TARNE`][cmd-hide-de-id], [`URSPRUNG`][cmd-origin-de-id], [`ZEIGE`][cmd-show-de-id]
4. [`BANNER`][cmd-banner-de-id], [`EMAIL`][cmd-email-de-id], [`OPTION`][cmd-option-de-id], [`PASSWORT`][cmd-password-de-id]
5. [`KONTAKTIERE`][cmd-contact-de-id]
6. [`BOTSCHAFT`][cmd-message-de-id]
7. [`BETRETE`][cmd-enter-de-id]; 1. Versuch
8. [`BENUTZE`][cmd-use-de-id]
9. [`VERLASSE`][cmd-leave-de-id]
10. [`BETRETE`][cmd-enter-de-id]; 2. Versuch
11. [`ATTACKIERE`][cmd-attack-de-id]
12. [`RESERVIERE`][cmd-reserve-de-id], [`BEANSPRUCHE`][cmd-claim-de-id]
13. [`BETRETE`][cmd-enter-de-id]; 3. Versuch
14. [`GIB KOMMANDO`][cmd-give-de-id]
15. [`VERGISS`][cmd-forget-de-id]
16. [`GIB`][cmd-give-de-id]
17. [`REKRUTIERE`][cmd-recruit-de-id] \*
18. [`ZERSTÖRE`][cmd-destroy-de-id]
19. [`FOLGE`][cmd-follow-de-id] wird gesetzt
20. [`BEFOERDERE`][cmd-promote-de-id]
21. [`BEZAHLE NICHT`][cmd-pay-not-de-id] Stellt Funktion und Unterhaltskosten für das entsprechende Gebäude ein.
22. Unterhaltskosten für unterhaltspflichtige Gebäude fallen an; sonst haben sie keine Funktion!
23. [`STIRB`][cmd-quit-de-id]
24. [`ZAUBERE`][cmd-cast-de-id]
25. [`LEHRE`][cmd-teach-de-id]
26. [`LERNE`][cmd-learn-de-id]
27. [`MACHE TEMP`][cmd-make-de-id] \*
28. [`FORSCHE`][cmd-research-de-id], [`PFLANZE`][cmd-plant-de-id], [`SPIONIERE`][cmd-spy-de-id], [ZÜCHTE][cmd-group-de-id]
29. [`UNTERHALTE`][cmd-entertain-de-id] \*
30. [`ARBEITE`][cmd-work-de-id] \*
31. [`TREIBE`][cmd-tax-de-id] \*
32. [`KAUFE`][cmd-buy-de-id] \*
33. [`VERKAUFE`][cmd-sell-de-id] \*
34. [`BEKLAUE`][cmd-steal-de-id] \*
35. Schiffe mit mangelnder Besatzung nehmen Schäden
36. `BETRETE`[cmd-enter-de-id]; 4. Versuch
37. [`NACH`][cmd-move-de-id] und [`ROUTE`][cmd-route-de-id], dabei wird auch [`FAHRE`][cmd-ride-de-id] und [`TRANSPORTIERE`][cmd-carry-de-id] ausgeführt und Verfolger folgen
38. [`BEWACHE`][cmd-guard-de-id] an; das geht nur, wenn die Einheit sich nicht bewegt hat
39. Schiffe treiben auf hoher See
40. [`DEFAULT`][cmd-default-de-id]
41. leere Einheiten werden beseitigt
42. die Bauern, Pferde und Wälder vermehren sich, falls möglich; die übriggebliebenen Bauern wandern umher
43. Silber für die Versorgung der Einheiten wird abgezogen
44. [`SORTIERE`][cmd-sort-de-id]
45. [`NUMMER`][cmd-number-de-id]

\* So markierte Befehle werden "gerecht" aufgeteilt. Siehe [Erläuterungen][erlauterungen-id] unten.

Die Befehle müssen aber nicht zwingend in dieser Reihenfolge eingegeben werden. Es ist durchaus zulässig, folgendes einzugeben:

    GIB TEMP 5 300 Silber
    MACHE TEMP 5
      REKRUTIERE 1
      KÄMPFE NICHT
      LERNE HOLZFÄLLEN
    ENDE

Die neue Einheit wird zuerst erschaffen, kämpft nicht mehr, erhält 300 Silber, rekrutiert 1 und lernt schlussendlich Holzfällen - obwohl das nicht der Reihenfolge entspricht, in der die Befehle eingegeben wurden.

<!-- bad anchor -->
[](){ #erlauterungen-id }

## Erläuterungen

Gleichrangige Befehle verschiedener Einheiten werden normalerweise in der Reihenfolge abgearbeitet, wie sie im Report erscheinen.  
Also zum Beispiel erst alle GIB-Befehle der ersten Einheit, dann alle GIB-Befehle der zweiten Einheit, später alle `REKRUTIERE`-Befehle der ersten Einheit, dann der zweiten und so fort.  
Auch der [Materialpool][materialpool] funktioniert üblicherweise in dieser Reihenfolge: Einheiten, die weiter oben in der Reihenfolge stehen, werden also zuerst "befragt", ob sie einen Gegenstand hergeben können.  
Die Reihenfolge kann sich jedoch durch bestimmte Befehle verändern. Dazu gehören `BETRETE`, `VERLASSE`, `MACHE TEMP`, `GIB KOMMANDO` und `GIB SCHIFF`.  
Das genaue Verhalten wird nicht garantiert! Deshalb sollte man im Zweifel Befehle so geben, dass die Einheitenreihenfolge dafür keine Rolle spielt.

Bei Befehlen, deren Resultat eine Obergrenze hat, z.B. die maximale Menge an Bäumen in der Region bei `MACHE Holz`, die maximale Zahl von Rekruten bei `REKRUTIERE` oder dem Regionssilber bei `UNTERHALTE` und `TREIBE`, kann es vorkommen, dass mehrere Einheiten in Konkurrenz zueinander stehen. In diesem Fall wird versucht, das knappe Gut anteilig an der Menge zu verteilen, die jede Einheit produzieren könnte, wenn es unbegrenzt wäre. Hierbei kann es zu Abweichungen kommen, und eine Einheit eventuell leer ausgehen. Ebenfalls betroffen sind die Befehle `VERKAUFE, KAUFE` und `ARBEITE`.

Betrete 1./2./3./4. Versuch  
Das bedeutet, dass man vor einem Angriff noch eine Burg betreten kann. Nach dem Kampf, kann man es nochmal versuchen, denn die Vorbesitzer könnten inzwischen tot oder geflohen sein.

Es bedeutet nicht, dass Einheiten, die ein Schiff verlassen, noch in derselben Runde attackieren können, da sich der Server merkt, wer Schiffe verlassen hat, und das entsprechend abfängt.

## Siehe auch

- [Befehle][befehl]
- [Kurzbeschreibung][kurzbeschreibung]

Weiterlesen: [Kurzbeschreibung][kurzbeschreibung].

<!-- From [https://wiki.eressea.de/index.php?title=Befehlsreihenfolge/de&oldid=13925] -->
