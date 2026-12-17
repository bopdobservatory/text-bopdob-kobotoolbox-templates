# Adré Frontier Observatory (AFO) — KoBoToolbox Templates
*(Formerly operating as the Border Observatory for Peace and Development - BOPD)*

> **Institutional Transition Notice:** As of November 2026, this entity formally operates under its registered institutional designation, **Adré Frontier Observatory (AFO)**, registered in Rwanda with the **Rwanda Development Board (RDB)**. All data collection architectures, **XLSForm v5** templates, and field enumeration protocols established under BOPD remain fully active and binding under AFO.

An open-source repository hosting the official **KoBoToolbox (XLSForm v5)** survey structures, standard operating procedures, and data schemas deployed by the **Adré Frontier Observatory (AFO)**. This infrastructure supports localized, micro-regional field analytics across critical transborder corridors, specifically focusing on the **Adré (Chad) – El Geneina (Sudan)** frontier corridor.

---

### 📊 Overview & Mission
**Adré Frontier Observatory (AFO)** operates as an independent open-data enterprise monitoring cross-border socioeconomic dynamics, conflict risks, and market telemetry under the **Dynamic Frontier Assessment Framework (DFAF v2.0)** to support global humanitarian response and regional stabilization. By utilizing flexible data models, this framework captures grassroots realities where traditional macro-level indicators fail.

---

### 🛠️ Field Infrastructure & Data Architecture
Our digital survey infrastructure is built using open-source tools (**XLSForm v5 / XML** formats via **2FA-secured KoBoToolbox**) to ensure seamless replication, strict security, and operational transparency.

#### Key Tracked Indicators
* **Market Price Telemetry:** Grassroots tracking of critical commodity baskets (grains, subsidized imports, fuel distribution arrays, and calibrated local units).
* **Dual-Channel Exchange Grids:** Parallel market tracking for Central African CFA Franc (`XAF`) to Sudanese Pound (`SDG`) exchange rates.
* **Liquidity Premium Framework:** Automated statistical tracking separating Physical Cash variations from Digital Transfers (e.g., Bankak application transaction baselines).

---

### 🧮 Embedded Data Engineering & Calculations
To mitigate human input errors and preserve data integrity at scale, the templates incorporate embedded calculation logic. For instance, the **Cash Premium Percentage Indicator** is calculated in the backend via the following XLSForm expression:

```excel
(${xaf_to_sdg_bankak} - ${xaf_to_sdg_cash}) div${xaf_to_sdg_cash} * 100
