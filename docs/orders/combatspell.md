---
# cSpell:locale en-GB
alias: cmd-combatspell
---

[](){ #cmd-combatspell-id }

# `COMBATSPELL`

**`COMBATSPELL`**` [LEVEL `*`n`*`] "<spell>"`  
**`COMBATSPELL`**`["<spell>"] NOT`  

The spell mentioned is chosen - depending on the spell - as a pre-, post-, or normal combat spell.  

Optionally, a level can be specified, which can be useful, for example, to save aura for a post-combat spell.  
The chosen spells are automatically used by the unit should it become involved in combat.  

With `COMBATSPELL <spell> NOT` or `COMBATSPELL NOT` the setting of one or all combat spells is undone.  

Not all spells are combat spells, this can be found in the description of the spells you receive in the game.  
The description of a spell can be shown again using the [`SHOW`][cmd-show] order.  

## See also

- [Magic][magic-id]
- [`CAST`][cmd-cast]

<!-- From [https://wiki.eressea.de/index.php?title=COMBATSPELL&oldid=16818] -->

[cmd-cast]: [[cmd-cast]]
[cmd-show]: [[cmd-show]]
