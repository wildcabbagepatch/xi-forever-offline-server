# Simulations

Measured fights for the balance of the optional jobs (Dancer, Scholar, Geomancer, Rune Fencer). They write down numbers for a person to read. They are not tests, so they are not in `scripts/tests` and no check runs them.

| File | What it measures |
|---|---|
| `optional_jobs_reference.lua` | Damage of every job in artifact, artifact +1 and relic armour (over an hour) |
| `optional_jobs_fights.lua` | Damage of each new job beside an older one with the same weapon |
| `optional_jobs_healer.lua` | White Mage and Scholar healing a player under attack |
| `optional_jobs_party.lua` | What a Bard or a Geomancer adds to a Thief |
| `optional_jobs_party6.lua` | A party of six with one place changed at a time |
| `optional_jobs_tank.lua` | Paladin and Rune Fencer as the tank |

## Running one

`xi_test` only loads files from `scripts/tests`, so copy the file there first, and do not commit the copy:

1. Copy, for example, `optional_jobs_fights.lua` to `scripts/tests/modules/`.
2. Switch the jobs on (`ENABLE_SCH_DNC`, `ENABLE_GEO_RUN`). Cases that need a job whose switch is off are left out.
3. Run `xi_test --file optional_jobs_fights`.
4. Delete the copy.

The helpers and gear lists are in `modules/custom/tests` (`lib_optional_fight.lua`, `lib_optional_switch.lua`, `job_gear_sets_data.lua`, `optional_jobs_sets.lua`).
