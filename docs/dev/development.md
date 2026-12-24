---
# cSpell:locale en-GB
alias: development
---

[](){ #development-id }

# Development

This page is intended to bring developers of different tools or script developers together or to address questions that arise again and again.

## Newsgroups & mailing lists

A good starting point for discussions is the [E-Client List][web-eclient-list] and the Magellan Development List.

## Tools

- [Magellan][web-magellan]
- [CSMapFx][web-csmapfx]
- [Vorlage][web-vorlage]
- [crtools][web-crtools]

### Interesting development plugins

- [ExtendedCommands Plugin][web-extendedcommands-plugin] for Magellan
- [FFTools 2] for Magellan

## Format

- [CR format][cr-format-id]

## Scripts

When automating Eressea factions, the same problems arise again and again.  
Of course, everyone has a slightly different approach, but fundamentally the problem areas are the same.  
So that you don't have to start over again and maybe get some ideas, I would like to create a kind of treasure trove for automation here.
Such questions are independent of the tool used.  

Of course, links to (tool-specific) script collections are also helpful.  

### Script collections

- [Script collection] for [Vorlage][vorlage-id] on the Vorlage homepage

### Recurring questions

- [Trading automation][trading-automation-id]
- [Transport automation][transport-automation-id]
- [Automation of learning chains][automation-of-learning-chains-id]
- [Production][production-id]
- [Pathfinding automation][pathfinding-automation-id]
- [Event response automation][event-response-automation-id]

### Optimization problems

The central questions can often only be solved (almost) optimally by solving complex optimization problems.  
You will encounter many fundamental optimization problems.  

This is exactly the right thing for (prospective) computer scientists to deal with algorithms in practice that solve such optimization problems in a reasonable amount of time.

- [Way finding / Route calculation][pathfinding-optimisation-id] ([A* search algorithm])
- [Learning chain optimisation][learning-chain-optimisation-id] (A* search algorithm, [backpack problem])
- [Transportation and trading systems][transport-optimisation-id] (travelling salesman, Backpack problem)
- [Production optimisation][production-optimisation-id] (backpack problem)

<!-- From [https://wiki.eressea.de/index.php?title=Entwicklung&oldid=8216] -->

[web-eclient-list]: http://groups.google.com/group/eressea-client
[web-magellan]: http://magellan-client.sf.net
[web-csmapfx]: https://github.com/ennorehling/csmapfx
[web-vorlage]: https://gulrak.de/pbemtools/
[web-crtools]: http://sourceforge.net/project/showfiles.php?group_id=91825&package_id=128120
[web-extendedcommands-plugin]: https://web.archive.org/web/20080407210540/http://magellan.log-out.net/extcmds/
[FFTools 2]: https://github.com/FieteFietz/FFTools
[Script collection]: https://web.archive.org/web/20081019033601/http://www.gulrak.net/wiki/view/Gulrak/VorlageSkripte
[backpack problem]: https://en.wikipedia.org/wiki/Knapsack_problem
[A* search algorithm]: https://en.wikipedia.org/wiki/A*_search_algorithm
