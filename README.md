# Adré Frontier Observatory (AFO) - KoBoToolbox Templates
*(Formerly operating as the Border Observatory for Peace and Development - BOPD)*

> **Institutional Transition Notice:** As of November 2026, this entity formally operates under its registered institutional designation, **Adré Frontier Observatory (AFO)**. All data collection architectures, XlsForm templates, and field enumeration protocols established under BOPD remain fully active and binding under AFO.

An open-source repository hosting the official KoboToolbox survey structures, standard operating procedures, and data schema deployed by the Adré Frontier Observatory (AFO). This infrastructure supports localized, micro-regional field analytics across critical transborder corridors, specifically focusing on the Adré (Chad) – El Geneina (Sudan) border corridor.


📊 Overview & Mission
The BOPD Observatory operates as an independent open-data hub aimed at monitoring cross-border socioeconomic dynamics, conflict risks, and market telemetry to support global humanitarian response and regional stabilization. By utilizing flexible data models, this framework captures grassroots realities where traditional macro-level indicators fail.

🛠️ Field Infrastructure & Data Architecture
Our digital survey infrastructure is built using open-source tools (XLSForm/XML formats via KoboToolbox) to ensure seamless replication and operational transparency.

Key Tracked Indicators
• Market Price Telemetry: Grassroots tracking of critical commodity baskets (grains, subsidized imports, fuel distribution arrays).
• Dual-Channel Exchange Grids: Parallel market tracking for Central African CFA Franc (XAF) to Sudanese Pound (SDG) exchange rates.
• Liquidity Premium Framework: Automated statistical tracking separating Physical Cash variations from Digital Transfers (e.g., Bankak application transaction baselines).

🧮 Embedded Data Engineering & Calculations
To mitigate human input errors and preserve data integrity at scale, the templates incorporate embedded calculation logic. For instance, the Cash Premium Percentage Indicator is calculated in the backend via the following XLSForm string:

excel
( \${xaf_to_sdg_bankak} - \({xaf_to_sdg_cash} ) div\){xaf_to_sdg_cash} * 100


Note: This calculation runs instantly on the server upon form submission, providing global logistics analysts with an objective measure of local liquidity strain.

🔒 Data Privacy & Governance Statement
This repository contains only the functional logic, field mapping variables, and structural forms (templates) . In accordance with BOPD data security protocols and institutional humanitarian standards, no active field submission entries, personal identifiers, or raw data responses are hosted here. Active telemetry data streams are routed securely through dedicated, encrypted cloud repositories managed privately by the observatory management.

🤝 Open Source & Replication Compliance
In alignment with global open-science principles and institutional incubator frameworks, all schema configurations in this repository are published under the public domain for free integration by international non-governmental organizations (INGOs) and policy researchers.

───

For administrative questions, policy updates, or to access our published strategic briefs, visit our primary publication dashboard at BOPD Substack.

