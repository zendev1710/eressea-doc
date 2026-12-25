---
# cSpell:locale en-GB
alias: orders-sequence
---

[](){ #orders-sequence-id }

# Orders sequence

Eressea's orders are evaluated in a fixed sequence. Orders with the same number are executed at the same time or the exact sequence is irrelevant.

1. new default orders are set
2. [`GROUP`][cmd-group-id], [`MAKE TEMP`][cmd-make-id]
3. [`NAME`][cmd-name-id], [`DESCRIBE`][cmd-describe-id], [`GUARD NOT`][cmd-guard-id], [`HELP`][cmd-help-id], [`COMBAT`][cmd-combat-id], [`COMBATSPELL`][cmd-combatspell-id], [`HIDE`][cmd-hide-id], [`ORIGIN`][cmd-origin-id], [`SHOW`][cmd-show-id]
4. [`BANNER`][cmd-banner-id], [`EMAIL`][cmd-email-id], [`OPTION`][cmd-option-id], [`PASSWORD`][cmd-password-id]
5. [`CONTACT`][cmd-contact-id]
6. [`MESSAGE`][cmd-message-id]
7. [`ENTER`][cmd-enter-id]; 1st attempt
8. [`USE`][cmd-use-id]
9. [`LEAVE`][cmd-leave-id]
10. [`ENTER`][cmd-enter-id]; 2nd attempt
11. [`ATTACK`][cmd-attack-id]
12. [`RESERVE`][cmd-reserve-id], [`CLAIM`][cmd-claim-id]
13. [`ENTER`][cmd-enter-id]; 3rd attempt
14. [`GIVE CONTROL`][cmd-give-id]
15. [`FORGET`][cmd-forget-id]
16. [`GIVE`][cmd-give-id]
17. [`RECRUIT`][cmd-recruit-id][^1]
18. [`DESTROY`][cmd-destroy-id]
19. [`FOLLOW`][cmd-follow-id] is set
20. [`PROMOTE`][cmd-promote-id]
21. [`PAY NOT`][cmd-pay-not-id]; stops operation and maintenance costs for the corresponding building.
22. maintenance costs for buildings are accounted for. If they cannot be raised, the building has no effect for that turn!
23. [`QUIT`][cmd-quit-id]
24. [`CAST`][cmd-cast-id]
25. [`TEACH`][cmd-teach-id]
26. [`LEARN`][cmd-learn-id]
27. [`MAKE TEMP`][cmd-make-id][^1]
28. [`RESEARCH`][cmd-research-id], [`PLANT`][cmd-plant-id], [`SPY`][cmd-spy-id], [`GROW`][cmd-grow-id]
29. [`ENTERTAIN`][cmd-entertain-id][^1]
30. [`WORK`][cmd-work-id][^1]
31. [`TAX`][cmd-tax-id][^1]
32. [`BUY`][cmd-buy-id][^1]
33. [`SELL`][cmd-sell-id][^1]
34. [`STEAL`][cmd-steal-id][^1]
35. ships with insufficient crew suffer damage
36. ENTER; 4th attempt
37. [`MOVE`][cmd-move-id] and [`ROUTE`][cmd-promote-id], including [`RIDE`][cmd-ride-id] and [`CARRY`][cmd-carry-id] are executed, and units ordered to FOLLOW other units do so
38. [`GUARD`][cmd-guard-id]; this only works if the unit has not moved.
39. ships drift on the high seas
40. [`DEFAULT`][cmd-default-id]
41. empty units are removed
42. peasants, horses and trees grow, if possible; the remaining peasants move into other regions
43. silver for units maintenance is subtracted
44. [`SORT`][cmd-sort-id]
45. [`NUMBER`][cmd-number-id]

[^1]: Orders marked like this are divided "fairly"; see [notes][notes] below.

However, the orders do not necessarily have to be entered in this order.  
It is perfectly permissible to enter the following:

```text
GIVE TEMP 5300 Silver
MAKE TEMP 5
    RECRUIT 1
    COMBAT NOT
    LEARN FORESTRY
END
```

Here the orders sequence is: The new unit is first created, no longer joins combats, receives 300 silver, recruits 1, and finally learns forestry - although this is not the sequence in which the orders were written.

[](){ #notes-id }

## Notes

Orders of the same rank from different units are normally processed in the sequence in which they appear in the report.  
For example, first all GIVE orders of the first unit, then all `GIVE` orders of the second unit, then all `RECRUIT` orders of the first unit, then the second and so on.  
The [items pool][items-pool-id] also usually works in this way: units higher up in the region are first "asked" if the can share a certain item.  
However, this sequence can be changed by certain orders.  
These include `ENTER, LEAVE, MAKE TEMP, GIVE CONTROL` and `GIVE SHIP`.  
The exact behaviour is not guaranteed! Therefore, if in doubt, give orders in such a way that the unit sequence does not matter.  

For orders where the result has an upper limit, for example the maximum number of trees in the region for `MAKE wood`, the maximum number of recruits to `RECRUIT` or the region's money for `ENTERTAIN` and `TAX`, it may happen that several units are in competition.  
In this case, we try to distribute the scarce good in proportion to the quantity that each unit could produce if it were unlimited.  
In this case, there may be gaps and a unit may end up with nothing.  
The `SELL`, `BUY` and `WORK` orders are also affected.  

About `ENTER` 1st/2nd/3rd/4th attempt  
This means that you can still enter a castle before an attack.  
After the fight, a unit may try to enter again, as the former owner might be dead or has fled in the meantime.  

It does not mean that units leaving a ship can still attack in the same turn, as the server remembers who left ships and intercepts it accordingly.

## See also

- [Orders][orders-id]
- [Orders short description][list-of-orders-id]

<!-- TODO: check -->
<!-- - [short description DE/EN]-->

Continue reading: [Short Description][list-of-orders-id].

<!-- From [https://wiki.eressea.de/index.php?title=Befehlsreihenfolge/en&oldid=13988] -->
