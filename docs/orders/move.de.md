---
# cSpell:locale de
---

[](){ #cmd-move-de-id }

# `NACH`

*[Langer Befehl][short-and-long-orders-de-id].*  

**`NACH`**` `*`himmelsrichtung`*`[`*`himmelsrichtung`*`]...`  

Mit dem Befehl `NACH` bewegt sich die Einheit durch die Welt von Eressea. Die Himmelsrichtungen sind in Eressea Nordosten, Nordwesten, Osten, Westen, Südosten und Südwesten. Die Koordinaten werden nicht verwendet.

<div class="sortable" markdown="1">

| Richtung     | Abkürzungen   |
|--------------|---------------|
| `Nordosten`  | `NO`, `NordO` |
| `Osten`      | `O`           |
| `Südosten`   | `SO`, `SüdO`  |
| `Nordwesten` | `NW`, `NordW` |
| `Westen`     | `W`           |
| `Südwesten`  | `SW`, `Südw`  |

</div>

Der Befehl hat ein besonderes Verhalten, was [Defaultbefehle][cmd-default-de-id] betrifft, also Befehle, die die Einheit in der Folgewoche in der [Zugvorlage][orders-de-id] bekommt: Der NACH-Befehl wird nicht in die Vorlage übernommen.  
Stattdessen werden die langen Befehle übernommen, die die Einheit in der letzten Woche in der Vorlage hatte.

Vorlage:

```text
LERNE Reiten
@GIB x 100 Silber
```

Eingeschickte Befehle

```text
NACH w
```

Vorlage nächste Woche:

```text
LERNE Reiten
```text

## Siehe auch

- [Reisen][movement-de-id]
- [`ROUTE`][cmd-route-de-id]
- [`FOLGE`][cmd-follow-de-id]
- [`DEFAULT`][cmd-default-de-id]

<!-- From [https://wiki.eressea.de/index.php?title=NACH&oldid=16729] -->
