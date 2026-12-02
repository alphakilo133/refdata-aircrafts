# Project rules

- Reply in Russian, briefly. Never commit on your own initiative, only when the user explicitly asks.
- The common plan for all projects: `C:\Dev\planning\week.md` (the scope of the week). If a task is not in it, say that it is **out of plan** and ask whether to add it to the scope, do it as a one-off or postpone it. Mark in `week.md` what has been done.

## Aircraft type JSON format

The file `<ICAO>.json` lives in `src/main/resources/eurocontrol/` (the first catalogue in the search) or `doc8643/` (if the type is not in eurocontrol); the search order in `AircraftPerformanceDatabase`: `eurocontrol`, `doc8643`, `sbd`, `manual`. New types without Eurocontrol data go to `doc8643/`. Format: 2-space indent, LF, no trailing newline, fields strictly in this order. **All 16 fields** are filled:

| Field | What | Units |
|---|---|---|
| `icaoCode` | ICAO type code | |
| `manufacturer` | manufacturer (`Pilatus`, `Dassault`, `Gulfstream`) | |
| `model` | model without a hyphen, like the type code (`PC24`, `PC12`, `Falcon 8X`, `G700`) | |
| `doc8643type` | doc8643 type: class, number and kind of engines (`L1T`, `L2J`, `L2P`, `L3J`) | |
| `approachCategory` | approach category by `landingVatIas`: A up to 90, B 91-120, C 121-140, D 141-165 | |
| `wakeTurbulenceCategory` | `L`, `M`, `H`, `J` (from doc8643) | |
| `mtow` | maximum take-off weight | kg |
| `takeoffDistance` | required take-off distance | m |
| `takeoffV2Ias` | V2 | kt IAS |
| `climbToFL240Rate` | average rate of climb to FL240 | ft/min |
| `cruiseTas` | cruise true airspeed | kt TAS |
| `cruiseCeiling` | cruise ceiling | ft |
| `maximumRange` | range | nautical miles |
| `descentToFL100Rate` | descent to FL100 | ft/min |
| `landingVatIas` | speed over the threshold (Vref/Vat) | kt IAS |
| `landingDistance` | required landing distance | m |

Samples: `doc8643/GA7C.json`, `doc8643/FA8X.json`, `doc8643/C510.json`. Sources: https://doc8643.com/aircraft/<ICAO> (convert mtow from tonnes to kg; distances, range, type, wake turbulence category), Eurocontrol (speeds, rate of climb), manufacturer data for what doc8643 does not have. `approachCategory` and `wakeTurbulenceCategory` are not read by the `AircraftPerformance` class at the moment (Gson ignores them), but they are filled. Do not change existing performance values without a request; append the missing fields.

## Release

1. Increase the patch number in `repositoryVersion` in `gradle.properties` (for example, `1.6.0` to `1.6.1`).
2. Commit with the message `refdata-aircrafts v1.6.1` (the number from `gradle.properties`).
3. Put the tag `v1.6.1` on this commit.
4. Push the commit and the tag (`git push` and `git push origin v1.6.1`).

A `v*` tag starts a build and `gradle publish` to GitHub Packages (`maven.pkg.github.com/alphakilo133/refdata-aircrafts`) in CircleCI; the login and the token are taken from the environment variables `GITHUB_PACKAGES_USER` and `GITHUB_PACKAGES_TOKEN`. The same version cannot be published twice. The libraries `simforge-commons` and `simforge-atmosphere` are in `libs/` of the project (maven layout), mymavenrepo is not used. Release only on the explicit request of the user.
