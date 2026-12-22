# Madden 12 Wii — 46-player roster import

- Full PLAY table: 1865 rows × 98 columns.
- Madden 27 replacement players retained: 876.
- Original Madden 12 players restored as roster fillers: 596.
- Active players: exactly 46 on each of the 32 teams.
- Remaining Free Agents (TGID 1009): 393.
- Legacy players renumbered only where needed to avoid collisions with Madden 27 jersey numbers: 177.
- PGID and POID are unique and equal; no player records were added or deleted.
- All Madden 27 replacement rows were preserved unchanged.

## Filler selection method
For each team, retained original Madden 12 players from that team's original PLAY export. The filler selection first addresses position-group minimums (QB 2, RB/FB 3, WR 5, TE 2, OL 8, DL 6, LB 5, DB 8, specialists 3), then fills remaining slots with the highest Madden 12 overall ratings. The final roster is exactly 46 players, so some position groups can exceed those targets when already represented by the Madden 27 selections.

Madden 27 player jersey numbers are preserved. If a retained Madden 12 player had a conflicting number, that legacy player was assigned an unused number appropriate to their Madden 12 position where possible.

Depth charts are unchanged; the user will set them manually in Madden 12. This file has been structurally validated but has not yet been imported into the DB Editor or tested in-game. Back up the database before import.
