# Watchtower review queue

Flags only. Nothing here changes truth_seed.json. Resolve an item by adding a new edition/clause/verification to the seed (then `watchtower.py log`), and set its status in watchtower/state.json to `resolved` or `dismissed` with a reason.

Open: 6  |  Total: 6  |  Updated: 2026-12-27

## WT-0004  external-change  (2026-12-27)

California Fire Code (Title 24 Part 9) ESS chapter: was "2025 CFC Part 9 with January 2026 errata; no supplement listed", now "2025 CFC Part 9 with January 2026 errata; 2025 intervening cycle SFM-03-25 proposes 1207 NFPA 855 ref 2023 to 2026 ed; supplement date not shown". ICC CAFC2025P2 pages returned client_error (edition title with Jan 2026 errata seen only in ICC search listing); BSC ISOR SFM-03-25 item 7-1 would replace NFPA 855-2023 refs in 1207 with 2026 ed (proposed, CAC 2026-02-17), no effective date stated

Evidence: <https://www.dgs.ca.gov/-/media/Divisions/BSC/03-Rulemaking/2025-Intervening-Cycle/CAC/2026-02-17-BFO-SDLF/SFM-03-25-ISOR-PT9.pdf>
Affects (2): `clause:CA-CFC-2022:1207`, `clause:CA-CFC-2025:1207`

## WT-0005  external-change  (2026-12-27)

CPUC Electric Rule 21 proceedings and tariff updates: was "R.25-08-004 opened 2025-08-20; latest resolution E-5260 2024-05-09", now "R.25-08-004 open (opened 2025-08-20); latest Rule 21 decision D.24-12-034 2024-12-23; no Rule 21 resolution listed; PD R.21-06-017 Track 3 FSC 2026-10-20 (Rules 2/3)". Rule 21 history page lists R.25-08-004 active and D.24-12-034 as newest decision, no resolutions; E-5260 not re-confirmed this week; also read PD mailed 2026-10-20 in R.21-06-017 (docs.cpuc.ca.gov M624/K559) on flexible service connections and smart inverter operationalization, edits Rules 2 and 3 not Rule 21, no legal effect until voted

Evidence: <https://www.cpuc.ca.gov/industries-and-topics/electrical-energy/infrastructure/rule-21-interconnection/rulemaking-and-regulatory-history>
Affects (1): `clause:CPUC-R21-CUR:Rule 21`

## WT-0006  discrepancy  (2026-12-27)

clause:CA-T24-P6-2025:140.10(b): 2025 Part 6 (CEC-400-2025-010-F) p366-367: Eq 140.10-B kWhbatt = (CFA x B)/(1,000 x C^0.5), B in Wh/ft2 CFA (Table 140.10-B), C = rated AC to AC round-trip efficiency, kWhbatt = Minimum Rated Usable Energy Capacity; Eq 140.10-C is the SARA-adjusted energy form; Eq 140.10-D kWbatt = kWhbatt/4. Seed BKWH kW_PVdc*B and BKW kW_PVdc*C (shared with 2022) do not match the 2025 form; title and locator match

Evidence: <https://www.energy.ca.gov/sites/default/files/2026-07/CEC-400-2025-010-F.pdf>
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
