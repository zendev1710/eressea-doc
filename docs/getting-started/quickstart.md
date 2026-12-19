---
# cSpell:locale en-GB
alias: quickstart
---

[](){ #quickstart-id }

# Quick start

This page gives you the minimum to play your first weeks in Eressea.  
For a complete guided example with a real report and orders file, see [The first round][first-round-id].  
For general advice, see [Beginner tips][beginner-tips].

## 1. Subscribe

Send an email to [eressea-server@kn-bremen.de](mailto:eressea-server@kn-bremen.de) with the subject `ERESSEA SUB` and your desired race (see [Races][races-id]).  
You will receive your first report with your [faction][factions-id] number, password and your starting unit.

## 2. Read your report

Every week you receive two reports with the same data:

- the **normal report** (NR) — a text file readable with any editor;
- the **computer report** (CR) — a file understood by tools like [Magellan][magellan-id] and [CSMap][csmap-id].

Beginners should use the normal report and a text editor: the first orders are rarely more than a dozen lines.

## 3. Write your orders

Answer to the server with the subject `ERESSEA <faction> ORDERS`, containing:

```text
ERESSEA 37wj "your-password"
REGION 0,0
UNIT vdko
    NAME FACTION "The Dragon Clan"
    PASSWORD "a-new-password"
    LEARN Forestry
    WORK
```

A unit can only perform **one long order** per week, but any number of short ones.  
See [Long and short orders][short-and-long-orders] and the [orders list][list-of-orders-id].

!!! warning "Danger"
    [Combat][war-id] can be a long action, even if you haven't attacked yourself: a battle in a region you don't [guard][cmd-guard] blocks the long order of **all** attacked units. Guard your regions from the first week you can be attacked.

## 4. Survive

- **Hunger kills**: each person needs 10 silver maintenance per week. Avoid [starvation][starvation-id] at all costs.
- **Earn silver**: [`ENTERTAIN`][cmd-entertain] and [`TAX`][cmd-tax] are the quickest income; use [`WORK`][cmd-work] only in an emergency.
- **Recruit and learn**: create units with [`MAKE TEMP`][cmd-make] + [`RECRUIT`][cmd-recruit] + [`LEARN`][cmd-learn].
- **Explore**: send single-person units to discover mountain and forest regions (ore and wood).

## 5. Use the tools

- [Magellan][magellan-id] reads the CR, displays it clearly and helps create orders.
- [ECheck][echeck-id] checks the spelling and parameter order of your orders; the server runs it automatically on incoming moves.

## Next steps

- [The first round][first-round-id] — a complete example with a real report and orders file.
- [Beginner tips][beginner-tips] — what to do (and avoid) in the first weeks.
- [Orders sequence][orders-sequence] — the fixed order in which the server evaluates your orders.
- [Skills][skills] — how learning and teaching work.

[cmd-entertain]: [[cmd-entertain]]
[cmd-guard]: [[cmd-guard]]
[cmd-learn]: [[cmd-learn]]
[cmd-make]: [[cmd-make]]
[cmd-tax]: [[cmd-tax]]
[cmd-work]: [[cmd-work]]
[cmd-recruit]: [[cmd-recruit]]
