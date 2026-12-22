# Madden NFL 12 Wii — Madden NFL 27 roster conversion

## Files
- `PLAY_FULL_TABLE_IMPORT.csv`: complete replacement for the Madden 12 PLAY table.
- `PLAYER_ROSTER_AUDIT.csv`: every selected player, Madden 27 source ID, jersey, positions, and mapped attributes.
- `TEAM_ROSTER_SUMMARY.csv`: selected-player counts by team.

## Build basis
- Source: Madden NFL 27 Launch Ratings CSV (2365 players across 32 teams).
- Role selection: highest OVR at QB, HB, optional FB, WR (3), TE (2), LT/LG/C/RG/RT (one each), LEDG/REDG (one each), DT (2), LB (3 selected across MIKE/SAM/WILL), CB (3), FS, SS, K, P, and LS when present. Duplicate jersey numbers are skipped.
- This is a ratings-based starting/regular-package roster derived from the Madden 27 launch snapshot, not a live depth-chart verification. Trades/roster moves after launch may not be reflected.
- Position conversion: LEDG→LE, REDG→RE, MIKE→MLB, SAM→LOLB, WILL→ROLB; other positions map directly.
- Existing Madden 12 PGIDs are reused. Players displaced from each old team roster are moved to Free Agents (TGID 1009). No records are appended; existing free-agent rows are retained.
- Mapped attributes are overwritten from Madden 27 ratings. Unmapped legacy fields are preserved from the reused Madden 12 record.
- Depth charts are not changed; set them manually in-game.

## Validation
- Madden 27 source records: 2365
- Madden 12 PLAY records: 1865
- Selected players: 876
- Legacy players moved to Free Agents: 805
- Final PLAY records: 1865
- Unique PGIDs: true
- Unique selected jersey numbers within each team: true
