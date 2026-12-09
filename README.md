<img width="1367" height="514" alt="Mass Balance Dashboard - 5" src="https://github.com/user-attachments/assets/f68d32e6-4bdb-4013-b752-0b02f35d3580" />
<img width="1366" height="562" alt="Mass Balance Dashboard - 4" src="https://github.com/user-attachments/assets/05a69fc1-bef5-4607-940a-777fed185acd" />
<img width="1335" height="540" alt="Mass Balance Dashboard - 3" src="https://github.com/user-attachments/assets/e1a9f418-8cbf-4b0d-b481-2e84a36d9d45" />
<img width="1307" height="582" alt="Mass Balance Dashboard - 2" src="https://github.com/user-attachments/assets/07f3ddae-09c7-45d4-8519-96c5f2914e96" />
<img width="1324" height="514" alt="Mass Balance Dashboard - 1" src="https://github.com/user-attachments/assets/36fb92d5-aa17-4c70-ae10-e93ec88b92fe" />
<img width="1157" height="587" alt="Auxillary breakup dashboard 4" src="https://github.com/user-attachments/assets/69b9db4d-872c-4926-85a2-dddde30367ce" />
<img width="1158" height="561" alt="Auxillary breakup dashboard 3" src="https://github.com/user-attachments/assets/a74d8828-0249-403a-88d5-3b555c7db6da" />
<img width="1164" height="656" alt="Auxillary breakup dashboard 2" src="https://github.com/user-attachments/assets/1ef3e6a7-0c82-4e80-b355-5d343e21cd8c" />
<img width="1152" height="672" alt="Auxillary breakup dashboard 1" src="https://github.com/user-attachments/assets/fc7d2f0f-4866-4f2a-b676-3a1d8e498ee0" />
<img width="1324" height="450" alt="Mass Balance Dashboard - 7" src="https://github.com/user-attachments/assets/5539f926-fa2f-4e01-a5a9-9de73d04bbd4" />
<img width="1228" height="626" alt="Mass Balance Dashboard - 6" src="https://github.com/user-attachments/assets/21918e31-7d48-4704-93ed-b055ab795485" />
# cogen-plant-excel-automation
Auxillary Power Breakup &amp; Mass Balance
# Cogeneration Power Plant — Automated Operational & Mass Balance Reporting

Automated native Microsoft Excel reporting models designed for daily performance monitoring, auxiliary power tracking, and thermodynamic mass balance reconciliation in a multi-turbine, multi-boiler cogeneration power plant.

---

## 1. Auxiliary Power Breakup & Specific Steam Consumption Model
**Workbook:** `workbooks/Auxiliary_Power_Breakup_Model.xlsx`

Automates daily auxiliary power accounting and plant efficiency KPIs directly from raw DCS historian exports.

* **Architecture:** `DCS Data` (510 tag parameters) $\rightarrow$ `PGR Cal` (daily aggregation & grid import/export reconciliation) $\rightarrow$ `Auxillary Breakup` (dynamic `TODAY()-1` management dashboard).
* **Key Automated KPIs:**
  * Gross & net generation across STG-1, STG-2, and STG-3 (`kW` / `kWh`)
  * Internal auxiliary power consumption (`kWh` and `%` of gross generation)
  * Specific Steam Consumption (`kg/kWh`) and Main/Process steam flows (`TPH`)
  * Equipment-group auxiliary breakup: Boiler Feed Pumps, ID/FD/PA Fans, CW/ACW Pumps, Cooling Tower Fans, CHP, Compressors, DM/WTP/ETP, and MCC feeders.

| Subsystem / Parameter | Unit | Sample Daily Output | Share / Benchmark |
| :--- | :---: | :---: | :---: |
| Total Gross Power Generation | kWh/day | 608,600 | 25.36 MW avg |
| Total Auxiliary Consumption | kWh/day | 62,733 | **10.31%** of gen. |
| Specific Steam Consumption | kg/kWh | 4.51 | Target: 5.50 |
| Boiler Feed Pumps (BFP) | kWh/day | 14,171 | 22.23% of aux. |
| Boiler Fans (ID, FD, PA) | kWh/day | 15,390 | 24.14% of aux. |
| Cooling Water & CT Fans | kWh/day | 11,925 | 18.71% of aux. |
| Other MCCs, Compressors & WTP | kWh/day | 21,247 | 33.87% of aux. |

---

## 2. Plant-Wide Steam & Water Mass Balance Model
**Workbook:** `workbooks/Cogen_Mass_Balance_Model.xlsx`

Reconciles daily water and steam mass flows across every major cycle boundary to detect meter drift, trap losses, or unaccounted blowdown/venting.

* **Architecture (11 Tabs):**
  * **Inputs:** `DCS Data`, `Manual Data` (startup losses, HPH tube availability, boiler vents), `Enthalpy` (steam/feedwater enthalpies), and `Flow Measuring Device`.
  * **Subsystem Balances:** `Makeup Balance`, `Deaerator Mass Balance`, `Turbine Mass Balance`, `Process Steam Mass Balance`, `Boiler Mass Balance`, and `Mass Balance`.
  * **Executive Exception Reporting:** `Summary Sheet` flags variances automatically (`ACHIEVED` / `NOT ACHIEVED` / `ABNORMAL`) against operational tolerances.

| S.No. | Mass Balance Boundary | Unit | Tolerance Target | Automated Check |
| :---: | :--- | :---: | :---: | :--- |
| 1 | DM Water Consumption vs. Deaerator Makeup | m³/day | $< 10$ | Tank stock & makeup reconciliation |
| 2 | Deaerator Inlet vs. Deaerator Outlet | m³/day | $< 10$ | Condensate + makeup vs. BFW flow |
| 3 | Turbine Inlet vs. Turbine Outlet | Ton/day | $< 10$ | Main steam vs. extraction + exhaust |
| 4 | Extraction Steam vs. Process Plant Supply | Ton/day | $0$ (Nil) | Header distribution variance |
| 5 | Feed Water vs. Main Steam Flow | Ton/day | $< 14$ | Boiler-level flowmeter verification |
| 6 | Boiler Steam vs. Turbine Inlet Steam | Ton/day | $< 10$ | Main steam header loss check |

---

## Tools & Methodology
* **Platform:** Native Microsoft Excel (`VLOOKUP`, multi-sheet dynamic referencing, conditional exception flags, date-driven reporting) — zero external add-ins required.
* **Domain Standards:** Aligned with Bureau of Energy Efficiency (BEE) Energy Audit & ISO 50001 EnMS performance tracking practices.
