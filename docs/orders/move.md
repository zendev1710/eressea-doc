---
# cSpell:locale en-GB
---

[](){ #cmd-move-id }

# `MOVE`

*[long order][short-and-long-orders-id].*  

**`MOVE`**` `*`direction`*`[`*`direction`*`]...`  

With the `MOVE` order the unit moves through the world of Eressea.

The cardinal directions in Eressea are north-east, north-west, east, west, south-east and south-west.

<div class="sortable" markdown="1">

| Direction   | Abbreviations  |
|-------------|----------------|
| `East`      | `E`            |
| `Northeast` | `NE`, `NorthE` |
| `Northwest` | `NW`, `NorthW` |
| `Southeast` | `SE`, `SouthE` |
| `Southwest` | `SW`, `SouthW` |
| `West`      | `W`            |

</div>

!!! note
    The coordinates (X, Y) are not used for this order.

The order has a special behaviour when it comes to [default orders][orders-template-and-default-orders-id], i.e. orders that the unit receives in the [move template][orders-id] the following week.
The `MOVE` order is not included in the template.
Instead, the long orders that the unit had in the template last week are adopted.  

Template:

```text
LEARN Ride
@GIVE x 100 Silver
```

Orders sent in :

```text
MOVE w
```

Next week's template:

```text
LEARN Ride
```

## See also

- [Movement][movement-id]
- [`ROUTE`][cmd-promote-id]
- [`FOLLOW`][cmd-follow-id]
- [`DEFAULT`][cmd-default-id]

<!-- From [https://wiki.eressea.de/index.php?title=MOVE&oldid=16729] -->
