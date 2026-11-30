# Watchtower review queue

Flags only. Nothing here changes truth_seed.json. Resolve an item by adding a new edition/clause/verification to the seed (then `watchtower.py log`), and set its status in watchtower/state.json to `resolved` or `dismissed` with a reason.

Open: 1  |  Total: 1  |  Updated: 2026-11-29

## WT-0001  discrepancy  (2026-11-29)

clause:CA-T24-P6-2022:140.10(b): 2022 Eq 140.10-B is kWhbatt = kWPVdc x B / D^0.5 (D = rated AC to AC round-trip efficiency; kWhbatt = rated useable energy capacity); seed BKWH expression kW_PVdc*B omits the D^0.5 divisor. Eq 140.10-C kWbatt = kWPVdc x C matches BKW. Note: 2025 edition (same row) uses a different form, Eq 140.10-B kWhbatt = (CFA x B)/(1000 x C^0.5) with B in Wh/ft2, Eq 140.10-C SARA adjustment, Eq 140.10-D kWbatt = kWhbatt/4

Evidence: <https://www.energy.ca.gov/sites/default/files/2022-12/CEC-400-2022-010_CMF.pdf>
Affects (1): `clause:CA-T24-P6-2022:140.10(b)`
