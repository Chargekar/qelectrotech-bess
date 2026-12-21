# Watchtower review queue

Flags only. Nothing here changes truth_seed.json. Resolve an item by adding a new edition/clause/verification to the seed (then `watchtower.py log`), and set its status in watchtower/state.json to `resolved` or `dismissed` with a reason.

Open: 5  |  Total: 5  |  Updated: 2026-12-20

## WT-0004  external-change  (2026-12-20)

California Fire Code (Title 24 Part 9) ESS chapter: was "2025 CFC Part 9 with January 2026 errata; no supplement listed", now "2025 CFC Part 9 with January 2026 errata; no supplement published; 2025 intervening cycle SFM 03/25 proposes 1207 refs move to NFPA 855-2026, adoption not shown". ICC CAFC2025P2 page unreachable (client error); ICC listing title still 'with January 2026 Errata'; SFM 03/25 ISOR item 7-1 deletes NFPA 855 2023 refs in 1207 and adopts 2026 ed; listed at BSC 2026-05-06 meeting, no adoption or effective date shown

Evidence: <https://www.dgs.ca.gov/-/media/Divisions/BSC/03-Rulemaking/2025-Intervening-Cycle/CAC/2026-02-17-BFO-SDLF/SFM-03-25-ISOR-PT9.pdf>
Affects (2): `clause:CA-CFC-2022:1207`, `clause:CA-CFC-2025:1207`

## WT-0005  discrepancy  (2026-12-20)

clause:CA-T24-P6-2025:140.10(b): 2025 Part 6 p365-368: 140.10(b) 'Battery energy storage system (BESS) requirements'; Eq 140.10-B kWhbatt = (CFA x B)/(1,000 x C^0.5), B in Wh/ft2 from Table 140.10-B keyed by building type and climate zone (CZ 1-16, NR allowed), C = AC to AC round-trip efficiency; Eq 140.10-C SARA adjustment; Eq 140.10-D kWbatt = kWhbatt/4. Seed row (shared 2022/2025) uses BKWH kW_PVdc*B, BKW kW_PVdc*C and TBESS keyed by building_type only in kWh/kWdc, so formulas, table key and units do not match the 2025 edition; title wording also differs

Evidence: <https://www.energy.ca.gov/sites/default/files/2025-07/CEC-400-2025-010-F_0.pdf>
Affects (1): `clause:CA-T24-P6-2025:140.10(b)`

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
