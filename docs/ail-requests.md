# What Husk needs from ail

All landed in ail 09cfac57 and are in every release since v0.1.0 (the current pin is v0.3.0): `fs.scan` (ADR 0927), `fs.volume` (0928), `fs.read_range` and `fs.trash` (0929). Husk uses them. Remaining wishes: `fs.trash` returning the new location for the undo manifest, and per-device byte totals.
