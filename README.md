# Building-Level Results Dataset  
## Optimizing Heat Pump and Electric Vehicle Flexibility through Predictive Home Energy Management Systems within Urban Energy Digital Twins

This repository provides the complete building-level results used in the scientific publication:

> **"Optimizing Heat Pump and Electric Vehicle Flexibility through Predictive Home Energy Management Systems within Urban Energy Digital Twins"**

---

## Overview

The dataset contains simulation results for **941 residential buildings**, evaluated across multiple scenarios of energy system configurations and control strategies.

Each row represents a **single building under a specific scenario**, enabling a detailed analysis of economic and operational outcomes at the building level.

---

## Data Structure

The dataset is provided in a **long format**:

- **One row per (building, scenario) combination**
- This allows flexible filtering, grouping, and statistical analysis

---

## Columns Description

| Column | Description |
|--------|------------|
| **UnitID** | Unique anonymized identifier for each building (control unit in the digital twin). |
| **Scenario** | Name of the evaluated scenario (e.g., *RB with BESS*, *LP without BESS*, *LP with BESS*). |
| **Scenario variant** | Additional specification of the scenario (e.g., *no BCG*, *with BCG*). |
| **EAC** | Equivalent Annual Cost (EUR), including both operational electricity costs and annualized investment costs. |
| **BS EFC** | Equivalent Full Cycles of the Battery Storage System (BESS) over one year. |
| **Sim. PV max P [kWp] (rounded)** | Installed peak power of the simulated photovoltaic system. Values are rounded to reduce identifiability of individual buildings. |
| **Sim. BS E [kWh]** | Usable energy capacity of the simulated battery storage system. |
| **Sim. HP electricity consumption [MWh] (rounded)** | Annual electricity consumption of the simulated heat pump. Values are rounded for privacy preservation. |
| **n EVs** | Number of simulated electric vehicles associated with the building. |
| **Sim. CS max P [kW]** | Maximum charging power of the building-level EV charging infrastructure. |

---

## Data Privacy and Anonymization

To preserve the privacy of the original buildings and prevent re-identification:

- Selected columns (e.g., PV capacity and heat pump consumption) are **rounded**
- No geographic identifiers or exact building characteristics are included
- All buildings are represented by anonymized IDs (**UnitID**)

This approach ensures:
- meaningful scientific analysis
- protection of sensitive real-world data

---

## Reproducibility

The dataset enables full reproduction of:

- Distributional analyses (e.g., EAC distributions)
- Correlation analyses (e.g., between cost reduction and building characteristics)
- Scenario comparisons at building level

The simulation framework used to generate this dataset is available separately:

> https://github.com/danielrenebayer/UrbanFireXDT

---

## License

This dataset is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

You are free to:
- Share (copy and redistribute the material)
- Adapt (remix, transform, and build upon the material)

Under the following terms:
- **Attribution** — You must give appropriate credit to the original authors.

Full license text:  
https://creativecommons.org/licenses/by/4.0/

---

## Disclaimer

This dataset is provided for research and educational purposes only.

- No warranty is given regarding accuracy or completeness  
- The authors are not responsible for any misuse or misinterpretation  
- No support or maintenance is guaranteed  

---

## Citation

If you use this dataset, please cite the corresponding publication:

> Bayer, D. R., Hu, M., Miller, C., Pruckner, M.  
> *Optimizing Heat Pump and Electric Vehicle Flexibility through Predictive Home Energy Management Systems within Urban Energy Digital Twins*

