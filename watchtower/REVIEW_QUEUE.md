# Watchtower review queue

Flags only. Nothing here changes truth_seed.json. Resolve an item by adding a new edition/clause/verification to the seed (then `watchtower.py log`), and set its status in watchtower/state.json to `resolved` or `dismissed` with a reason.

Open: 2  |  Total: 2  |  Updated: 2026-12-06

## WT-0001  discrepancy  (2026-12-06)

clause:CA-T24-P6-2022:140.10(b): 2022 Eq 140.10-B is kWhbatt = kWPVdc x B / D^0.5 (D = rated AC to AC round-trip efficiency; kWhbatt = rated usable energy capacity); seed BKWH kW_PVdc*B omits the D^0.5 divisor. Eq 140.10-C kWbatt = kWPVdc x C matches BKW. The same seed clause also covers 2025, where the form differs (CEC-400-2025-010-F): kWhbatt = (CFA x B)/(1000 x C^0.5), SARA adjustment Eq 140.10-C, kWbatt = kWhbatt/4

Evidence: <https://www.energy.ca.gov/sites/default/files/2022-12/CEC-400-2022-010_CMF.pdf>
Affects (1): `clause:CA-T24-P6-2022:140.10(b)`

## WT-0002  external-change  (2026-12-06)

NFPA 70 (NEC) current and next edition: was "2026 edition; proposed TIAs to 2026 ed (latest log 1915, comments closed 2026-07-07); next cycle A2028", now "2026 edition; TIA 26-2 (690.12(C)) issued; proposed TIAs latest log 1956 (comments closed 2026-11-20); next cycle A2028". Proposed logs 1952 (new 705.12(C)) and 1956 (new 705.102) on cord-and-plug power sources, for 2020/2023/2026 editions, not adopted. TIA 26-2 on 690.12(C) issued 2025-08-20, effective 2025-09-09, first recorded now (not new): https://docinfofiles.nfpa.org/files/AboutTheCodes/70/TIA_70_26_2.pdf

Evidence: <https://docinfofiles.nfpa.org/files/AboutTheCodes/70/NFPA_70_Proposed_TIA_1956.pdf>
Affects (42): `clause:NEC-2017:705.60`, `clause:NEC-2017:705.65`, `clause:NEC-2020:110.26(A)(1)`, `clause:NEC-2020:240.4(B)`, `clause:NEC-2020:240.6(A)`, `clause:NEC-2020:250.122`, `clause:NEC-2020:310.16`, `clause:NEC-2020:690.12`, `clause:NEC-2020:690.7(A)`, `clause:NEC-2020:690.8(A)(1)`, `clause:NEC-2020:705.11`, `clause:NEC-2020:705.12(B)(3)(1)`, `clause:NEC-2020:705.12(B)(3)(2)`, `clause:NEC-2020:705.12(B)(3)(3)`, `clause:NEC-2020:705.13` ...
