# Watchtower review queue

Flags only. Nothing here changes truth_seed.json. Resolve an item by adding a new edition/clause/verification to the seed (then `watchtower.py log`), and set its status in watchtower/state.json to `resolved` or `dismissed` with a reason.

Open: 3  |  Total: 3  |  Updated: 2026-12-13

## WT-0001  external-change  (2026-12-13)

NFPA 70 (NEC) current and next edition: was "2026 edition; proposed TIAs to 2026 ed (latest log 1915, comments closed 2026-07-07); next cycle A2028", now "2026 edition; TIAs 26-4 (500.30(A)) and 26-5 (501.15(B)(2)) issued 2025-08-20; proposed TIAs latest log 1956 (comments closed 2026-11-20); next cycle A2028". NFPA 70 cycle page returned no content; read TIA 26-4, TIA 26-5 (hazardous locations, outside watched articles) and proposed log 1956 (new 705.102, cord-and-plug utility notification, not adopted). TIA 26-2 (690.12(C)) not re-read this week

Evidence: <https://docinfofiles.nfpa.org/files/AboutTheCodes/70/NFPA_70_Proposed_TIA_1956.pdf>
Affects (42): `clause:NEC-2017:705.60`, `clause:NEC-2017:705.65`, `clause:NEC-2020:110.26(A)(1)`, `clause:NEC-2020:240.4(B)`, `clause:NEC-2020:240.6(A)`, `clause:NEC-2020:250.122`, `clause:NEC-2020:310.16`, `clause:NEC-2020:690.12`, `clause:NEC-2020:690.7(A)`, `clause:NEC-2020:690.8(A)(1)`, `clause:NEC-2020:705.11`, `clause:NEC-2020:705.12(B)(3)(1)`, `clause:NEC-2020:705.12(B)(3)(2)`, `clause:NEC-2020:705.12(B)(3)(3)`, `clause:NEC-2020:705.13` ...

## WT-0002  external-change  (2026-12-13)

California Energy Code (Title 24 Part 6): was "2025 Energy Code eff 2026-01-01; BESS capacity corrections NOA 2025-06-09; 2028 code adopt 2027 eff 2029-01-01 (docket 25-BSTD-03)", now "2025 Energy Code eff 2026-01-01; BESS capacity corrections NOA 2025-06-09; 2028 cycle docket 25-BSTD-03 measure proposals, adoption date not shown". Wording narrowed, not an issuer change: CEC page still shows 2025 code and the 2025-06-09 BESS corrections notice only; 2028 adoption and effective dates were not visible on the pages read (docket 25-BSTD-03 TN 270685 is a measure proposal)

Evidence: <https://www.energy.ca.gov/programs-and-topics/programs/building-energy-efficiency-standards/2025-building-energy-efficiency>
Affects (7): `clause:CA-T24-P6-2022:110.12`, `clause:CA-T24-P6-2022:140.10(a)`, `clause:CA-T24-P6-2022:140.10(b)`, `clause:CA-T24-P6-2022:150.1(c)14`, `clause:CA-T24-P6-2025:110.12`, `clause:CA-T24-P6-2025:140.10(a)`, `clause:CA-T24-P6-2025:140.10(b)`

## WT-0003  discrepancy  (2026-12-13)

clause:CA-T24-P6-2022:140.10(b): 2022 Part 6 p294-296: Eq 140.10-B kWhbatt = kWPVdc x B / D^0.5 (D = rated AC to AC round-trip efficiency; kWhbatt = rated useable energy capacity); seed BKWH kW_PVdc*B omits the D^0.5 divisor. Eq 140.10-C kWbatt = kWPVdc x C matches BKW

Evidence: <https://www.energy.ca.gov/sites/default/files/2022-12/CEC-400-2022-010_CMF.pdf>
Affects (1): `clause:CA-T24-P6-2022:140.10(b)`
