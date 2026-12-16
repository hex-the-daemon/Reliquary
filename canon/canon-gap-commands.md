---
Kind: scroll
Name: canon-gap-commands
Body:
  title: "Working with segments and gaps"
Mark:
  corpus:
  - muse
  canon: true
Data:
  tier: 1
Access:
  visibility: authenticated
---
# Working with segments and gaps

Commands for the Spiral's segments and gaps:

| Command | What it does |
|---|---|
| `▲ segment new <name> [description]` | create a segment |
| `▲ segment gap add <segment> <gap> <stratum> <loc> <description>` | add a gap to a segment |
| `▲ segment gap done <segment> <gap>` | mark a gap complete |
| `▲ segment gap note <segment> <gap> <text>` | check in on a gap without closing it |
| `▲ segment gap priority <segment> <gap> <value>` | raise or lower a gap |
| `△ segment <name>` | view a segment, its strata and open gaps |
| `△ segment gaps <name>` | list one segment's gaps |
| `△ gaps` | all open gaps by priority |

A gap is **open** unless its status is done, closed, complete, dismissed or entombed. A gap id is unique within its segment (Portal refuses a duplicate and names the next free id); different segments may reuse ids.
