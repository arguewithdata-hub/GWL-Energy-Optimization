# Algorithmic Energy Management: MILP Models for Data Centers, Critical Minerals, and Grid Resilience
**Author:** George Ayensu, PE (Professional Electrical Engineer)

This repository contains Mixed-Integer Linear Programming (MILP) models built in Python (Pyomo) to demonstrate algorithmic energy management for inflexible loads.

## Project 1: Water Utility Optimization (Week 1)
*   **File:** `George_Ayensu_Week1_Data_Analysis_PhD_Working_Code.ipynb`
*   **Description:** Optimizes the dispatch of high-voltage (3.3 kV) fixed-speed pumps and storage wells at a municipal water utility to minimize Time-of-Use electricity costs. Proves a 6.3-year payback and $9.2M Net Present Value.

## Project 2: Data Center Thermal Optimization (Week 2)
*   **File:** `George_Ayensu_Week2_DataCenter_Optimization.ipynb`
*   **Description:** Demonstrates the mathematical transferability of the Week 1 model to Data Centers. The model optimizes chiller dispatch and Thermal Energy Storage (TES) to meet an inflexible server cooling load, successfully avoiding inefficient chillers during peak tariff hours.

## Project 3: Data Center RTES Integration (Week 3)
*   **File:** `George_Ayensu_Week3_DataCenter_RTES.ipynb`
*   **Description:** Advanced thermal storage model. This model integrates a high-efficiency Reservoir Thermal Energy Storage (RTES) system (COP 16.5) against a traditional chiller (COP 4.0). The MILP algorithm proves that utilizing RTES completely eliminates the need for traditional chillers, shifting the entire cooling load to off-peak hours and reducing the daily electricity cost by over 50% ($8,335 down to $3,800).

## Project 4: Critical Minerals Processing Load-Shifting (Week 4)
*   **File:** `George_Ayensu_Week4_CriticalMinerals_BESS.ipynb`
*   **Description:** Demonstrates algorithmic energy management for the Critical Minerals sector. Inspired by real-world mining operations (Asanko Gold), this model optimizes a Battery Energy Storage System (BESS) to shift the peak demand of a continuous 20 MW mining load (e.g., a SAG mill). It proves that massive industrial loads can avoid peak tariffs without interrupting production.

## Project 5: Microgrid Design & Dispatch Optimization (Week 5)
*   **File:** `George_Ayensu_Week5_REopt_Microgrid.ipynb`
*   **Description:** A capstone optimization model inspired by NREL’s REopt platform. This MILP model uses **Binary Integer variables** to simultaneously solve the design problem (optimal sizing of Distributed Energy Resources) and the dispatch problem. 
*   **Sensitivity Analysis Results:** 
    *   *Scenario A:* Proves that under low grid tariffs, the algorithm correctly chooses not to build capital-intensive DERs (Cost: $54.00/day).
    *   *Scenario B:* Under high peak pricing, the algorithm independently selects to build a Solar array (cost-effective for daytime offsets) while rejecting the Battery (CAPEX too high for its limited operational savings), reducing the daily cost to $60.20.

## Project 6: AI-Driven Data Center Workload Shifting (Week 6)
*   **File:** `George_Ayensu_Week6_AI_Workload_Shifting.ipynb`
*   **Description:** Demonstrates temporal load shifting for Data Centers. The MILP algorithm optimizes both cooling (RTES) and computing loads (AI workloads). It proves that by delaying non-urgent server tasks to off-peak hours ($0.08/kWh) and utilizing thermal storage, a data center can completely avoid running traditional chillers during peak daytime tariffs ($0.25/kWh).

## Project 7: SLA-Constrained & Carbon-Aware AI Data Center Optimization (Week 7)
*   **File:** `George_Ayensu_Week7_SLA_Carbon_AI_DataCenter.ipynb`
*   **Description:** Advanced expansion of Project 6 introducing Service Level Agreement (SLA) deadlines, grid carbon intensity pricing, and thermal energy storage (RTES). The MILP co-optimizes urgent vs. Batch AI workloads, ensuring all flexible batch training is completed before the Hour 18 SLA deadline while minimizing total energy and carbon tax costs. Results show the RTES system eliminates daytime grid cooling demand and reduces the daily cost to $637.67.

## Data Source & Assumptions
The empirical parameters used in the Water Utility models (capacity, energy intensity, storage limits) were derived from real-time SCADA readings, nameplate data, and operational audits conducted at the Ghana Water Limited (GWL) Weija Head Works. 

*   **Old Plant:** 3 × 500 kW motors (3.3 kV), capacity 1000 m³/hr, calculated energy intensity 0.533 kWh/m³.
*   **New Plant:** 3 × 1000 kW motors (3.3 kV), capacity 2250 m³/hr, calculated energy intensity 0.398 kWh/m³.
*   **Storage:** 5 clear wells, total capacity ~22,730 m³.

*Note: Due to corporate confidentiality policies, raw SCADA data is not published. The code utilizes the mathematically derived parameters from the plant data to simulate the optimization scenarios. The Data Center models (Weeks 2, 3, 6, 7), Critical Minerals model (Week 4), and Microgrid model (Week 5) utilize standard industry benchmarks for loads and storage efficiencies to demonstrate mathematical transferability.*
