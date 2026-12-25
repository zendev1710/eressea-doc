---
# cSpell:locale de
---

[](){ #cmd-guard-de-id }

# `BEWACHE`

**`BEWACHE`**`[NICHT]`  

Einheiten können ihre Region bewachen.  
Dazu muss die Einheit mit mindestens einer [Waffe][weapons-summary-table-de-id] [bewaffnet][armed-de-id] sein und das passende Waffentalent haben.  
Ozeanregionen können nicht bewacht werden.

Wenn eine Partei eine Region bewacht, gelten für Einheiten, die mit ihr nicht [alliiert][alliances-de-id] sind ([`HELFE BEWACHE`][cmd-help-de-id] oder [`KONTAKTIERE`][cmd-contact-de-id]), folgende Einschränkungen:

- Sie können in dieser Region keine Steuern mehr eintreiben, Rohstoffe abbauen, [handel][silver-trade-de-id] oder Bauern rekrutieren.
- Sie werden auf der Durchreise mit einer gewissen Wahrscheinlichkeit gestoppt.
- Befinden sie sich auf einem Schiff, so können sie nicht [`ARBEITE`][cmd-work-de-id], [`UNTERHALTE`][cmd-entertain-de-id], [`ATTACKIERE`][cmd-attack-de-id] oder sofort über Land weiterziehen.  
  Um die Aktionen in der Folgewoche ausführen zu können, müssen sie das Schiff erst [`VERLASSE`][cmd-leave-de-id] haben.

Wenn die Einheit nicht gesehen wird, beispielsweise weil sie ein höheres Tarnungstalent hat als das beste Wahrnehmungstalent der bewachenden Partei in der Region ist, so gelten die ersten beiden Beschränkungen nicht.

Es ist aber sehr wohl möglich in einer bewachten Region an Land zu unterhalten, auch wenn der Bewacher kein HELFE BEWACHE gesetzt hat.  
Allerdings ist es nicht möglich, wenn die Unterhalter Einheit an Bord eines Schiffes steht.

Geben mehrere Parteien gleichzeitig oder nacheinander den BEWACHE-Befehl, so bewachen sie alle die Region.  
Nur für Parteien, die mit *allen* bewachenden Parteien alliiert sind, gelten dann die obigen Einschränkungen nicht.

Parteien, die mit *mindestens einer* bewachenden Partei alliiert sind, können trotz Kämpfen noch lange Befehle (evtl. mit den obigen Ausnahmen) ausführen (siehe [Kampfende][end-of-battle-de-id]).

In der Runde, in der der `BEWACHE`-Befehl gegeben wurde, gelten all diese Beschränkungen allerdings noch nicht, denn die bewachende Einheit muss erst einmal herausfinden, wo fremde Einheiten überall Silber eintreiben könnten etc.  
Die bewachende Einheit wird sofort für alle anderen Einheiten in der Region sichtbar, egal wie hoch ihr Tarnungstalent ist.

Mit `BEWACHE NICHT` wird der Bewachungsstatus einer Einheit aufgelöst.  
Das passiert außerdem, wenn sich die Einheit fortbewegt.  
Einheiten mit dem Kampfstatus [KÄMPFE FLIEHE][cmd-combat-de-id] können nicht bewachen und Einheiten, aus denen im Kampf alle überlebenden Personen fliehen, beenden ebenfalls das Bewachen.

Wenn eine Einheit durch eine Region reist, die von mindestens einer nicht verbündeten Partei bewacht wird, hängt die Chance, dass sie aufgehalten wird von mehreren Faktoren ab:
Sie wird vergrößert durch die Anzahl der feindlichen Bewacher, den Regionstyp (es wird schwerer in Sümpfen, Gletschern, Bergen und Vulkanen), das Wahrnehmungstalent der feindlichen Bewacher, Amulette des Wahren Sehens, sowie die Größe der Burg des Regionsbesitzers, falls dieser nicht verbündet ist.  
Sie wird verringert durch die Anzahl der verbündeten Bewacher und das Tarnungstalent der Einheit, sowie [Ring der Unsichtbarkeit][ring-of-invisibility-de-id].

Hinweis: [Monster][monsters-de-id] Einheiten der Partei (ii) gelten durch ihre Klauen, Zähne, Krallen und sonstige Extremitäten prinzipiell als bewaffnet, auch wenn sie keine sichtbare Waffe tragen.  
Dies gilt auch für von Spielern magisch beschworene Monster.

In den [ersten Wochen][puppy-protection-de-id] kann deine Partei noch nicht bewachen.

## Siehe auch

- [`HELFE BEWACHE`][cmd-help-de-id]
- [Allianz][alliances-de-id]
- [`KONTAKTIERE`][cmd-contact-de-id]

<!-- From [https://wiki.eressea.de/index.php?title=BEWACHE&oldid=16839] -->
