# Landed Cost Calculator, Shipment Variance & Retailer Deduction Recovery Excel Template (FMCG & Import Margin Bridge)

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
![Platform: Excel 2021+ / M365 + Browser Demo](https://img.shields.io/badge/Platform-Excel%20%2B%20Browser%20Demo-2251FF)
![Tool type: Cost Accounting & Margin Recovery](https://img.shields.io/badge/Tool-Landed%20Cost%20%26%20Deduction%20Audit-051C2C)

<img width="1920" height="790" alt="image" src="https://github.com/user-attachments/assets/2b016445-ce04-4943-8a86-f1371b49f1a3" />

**An import landed cost calculator, shipment cost variance reconciliation model, and retailer chargeback/deduction recovery Excel workbook. Built for consumer goods (FMCG) importers, supply chain analysts, and commercial finance controllers to reconcile PO estimates against actual ocean freight, customs duty, FX, and port drayage—while auditing retail remittance deductions (including Woolworths, Coles, ALDI, Kmart, and Big W) to expose true SKU-level net margin.**

Designed specifically for **offshore sourcing and import distribution workflows**—spanning overseas factory POs, international ocean freight, Australian customs clearance (DAFF/ABF), local port drayage, and wholesale distribution into major retail chains (**Woolworths, Coles, ALDI, Kmart, and Big W**). Rather than replacing your ERP, general ledger, or customs broker, this Product Costing & Reconciliation Analyzer (PCRA) acts as an auditable decision-support layer answering one critical commercial question:

**After FOB purchase price, ocean freight, customs duty, local port handling, foreign exchange (FX) swings, and retailer remittance deductions are fully reconciled, what net product margin is actually left—and which exceptions require immediate dispute or repricing action?**

> **Try the workflow:** [Open the interactive Browser Demo](https://hyvoid.github.io/landed-cost-calculator-retail-deduction-excel/) — Explore a representative PO-to-shipment landed cost variance, FX impact decomposition, and retailer deduction workflow in your browser. This experience demonstrates the problem-solving process; it does not include the full multi-sheet analysis capabilities of the Excel workbook.
>
> **Use the Excel workbook:** [Get the Full PCRA Excel Workbook (.xlsx)](https://theseusworkshop.com/l/nakbxr?utm_source=github&utm_medium=GitHub%20README) — Obtain the 5-sheet dynamic-array Microsoft Excel template for offline shipment reconciliation, customizable retailer code mapping, remittance dispute tracking, and recurring monthly SKU profitability audits.

---

## Browser Demo vs. Full Excel Workbook at a Glance

PCRA is delivered as a **5-sheet Microsoft Excel workbook (`.xlsx`)** for full operational reconciliation, paired with a **GitHub Pages Browser Demo** so you can inspect the decision logic before adopting the workbook. The Browser Demo illustrates a bounded, representative slice of the costing and deduction logic; the complete batch reconciliation engine, editable rule tables, and management reporting live in the Excel workbook.

| Capability / Component | Browser Demo (GitHub Pages) | Full Excel Workbook (`.xlsx`) |
|---|:---:|:---:|
| **Best For** | Exploring the landed-cost and deduction workflow before adopting the workbook | Running recurring offline shipment reconciliations, deduction audits, and SKU margin reviews on real business data |
| **Access & Commercial Terms** | Free interactive browser trial (no signup or installation) | Paid Commercial Edition (one-time purchase, backed by a 30-day money-back guarantee) |
| **Offline Use & Data Storage** | Browser-based interactive walkthrough (treat as demo-only; use synthetic data when testing) | Runs 100% locally in Microsoft 365 / Excel 2021+ with full offline file ownership |
| **Save & Reuse Across Periods** | Session-oriented exploration only | Full local saving, repeatable period close templates, and archived monthly audit trails |
| **Rules & Mapping Tables (`01_Rules_Mapping`)** | Preset representative parameters and sample codes | Fully editable FX controls, duty/FTA tables, variance tolerances, and retailer deduction dictionaries (Woolworths, Coles, ALDI, Kmart, Big W, or custom accounts) |
| **Source Data Intake (`02_Source_Data`)** | Guided sample inputs | Structured paste-in tables for ERP PO estimates, freight/customs invoices, and remittance CSV exports (designed for batch reconciliation) |
| **Landed-Cost Baseline Engine (`03_Cost_Engine`)** | Simplified web demonstration of baseline costing | Full dynamic-array recalculation per PO and SKU with automated understatement flags |
| **Variance Decomposition & Deduction Triage (`04_Reconciliation`)** | Representative FX/freight variance and deduction classification preview | Full driver-by-driver reconciliation (FX, freight, duty, port/drayage), zero-residual arithmetic control, unmapped code alerts, owner assignments, and POD evidence checklists |
| **Executive Margin Bridge & Dispute Queue (`05_Management_Summary`)** | Illustrative margin bridge view | Full SKU margin waterfall (Book $\rightarrow$ Realized $\rightarrow$ Net Effective), exception priority queue, and retailer recovery summaries |
| **Technical Requirements** | Modern web browser | Microsoft 365 or Excel 2021+ (formula-driven dynamic arrays; no VBA macros) |

- **Try the interactive process:** [Launch the Browser Demo](https://hyvoid.github.io/landed-cost-calculator-retail-deduction-excel/)
- **Download the complete Excel tool:** [Get the Full Excel Workbook (.xlsx) on Theseus Workshop](https://theseusworkshop.com/l/nakbxr?utm_source=github&utm_medium=GitHub%20README)

---

## What It Helps You Track

Instead of managing disconnected freight forwarder invoices, customs entry sheets, and retailer remittance PDFs, PCRA unifies import cost accounting and commercial deduction auditing inside one structured workbook.

| Import & Retail Margin Pain Point | What the Workbook Handles | Key Cost Accounting & Margin KPIs / Decisions Supported |
| :--- | :--- | :--- |
| **Understated Standard / Estimated Landed Costs** | Recalculates baseline landed cost per PO and SKU from raw component rules (`03_Cost_Engine`), exposing omitted cost elements before they distort wholesale pricing. | Expected vs. recalculated standard landed cost ($/unit), baseline understatement audit flag |
| **Unallocated Ocean Freight, Duty & Port Charges** | Allocates actual container-level ocean freight, customs tariff duties, port terminal handling (THC), and local drayage across verified received unit quantities (`04_Reconciliation`). | Realized landed cost per unit, freight/duty/port/drayage cost split per SKU |
| **Blended FX vs. Logistics Cost Overruns** | Decomposes total shipment cost variance by isolating foreign exchange movement (budget vs. actual rate) from operational freight, duty, and port overruns. | Total landed cost variance ($ / %), FX variance driver, freight/duty/port overrun attribution, zero-residual check |
| **Illusory "Book Gross Margin" Reporting** | Builds a multi-stage SKU margin bridge (`05_Management_Summary`) connecting accounting book margin to realized shipment costs and post-sale retail deductions. | Book Gross Margin (%) $\rightarrow$ Realized Landed Margin (%) $\rightarrow$ Net Effective Margin (%), total margin erosion |
| **Cryptic Retailer Remittance & Chargeback Codes** | Normalizes fragmented deduction codes across major grocers and department stores into standardized commercial buckets (`01_Rules_Mapping` + `04_Reconciliation`). | Normalized deduction category (Trading Terms, Co-op, DIFOT/OTIF Fines, Ullage/Damage), unmapped `CLAIM-UNKNOWN` alerts |
| **Missed Retailer Claim & Chargeback Recoveries** | Flags high-value disputable deductions against configurable dollar thresholds, assigning dispute owners and required POD/delivery evidence checklists. | Recoverable deduction pool ($), dispute recovery status, prioritized SKU & claim action queue |

---

## Quick Start Workflow

The Excel workbook follows a structured **4-stage shipment-close and monthly financial reconciliation workflow**: configure your FX, duty, and retailer code mappings once, paste in raw ERP and remittance exports, audit the variance bridge, and trigger claim recoveries.

### Step 1: Configure FX Rates, Variance Thresholds & Retailer Deduction Mappings (`01_Rules_Mapping`)
Establish your commercial governance parameters and lookup tables once per reporting period:
- **Financial & FX Controls:** Set the reporting period, base accounting currency (e.g., `AUD` / `USD`), budgeted exchange rate, actual realized exchange rate, and target gross margin floor.
- **Exception Alert Thresholds:** Define acceptable landed-cost variance tolerances (%) and the dollar threshold for high-value retailer deduction alerts.
- **Tariff & Retailer Code Normalization:** Review customs duty rates and map proprietary retailer deduction codes (across Woolworths, Coles, ALDI, Kmart, Big W, or your own accounts) to standardized accounting categories, recoverability flags, owners, and evidence requirements.

### Step 2: Import PO Estimates, Customs Invoices & Retailer Remittance Statements (`02_Source_Data`)
Export raw transaction records from your ERP, inventory platform, customs broker, or retailer supplier portals (e.g., SAP, NetSuite, MYOB, Cin7, Dear/Unleashed, vendor remittance CSVs) and paste values into the designated input tables:
- **Purchasing & Receiving:** Purchase Order (PO) cost estimates and actual warehouse receipt quantities by SKU.
- **Logistics & Customs Clearance:** Actual international freight invoices, customs duty assessments, port charges, and domestic drayage bills.
- **Commercial Sales & Deductions:** Gross retailer sales invoices and line-item remittance deduction statements (retaining original document reference IDs for audit traceability).

### Step 3: Audit the Landed Cost Engine & Variance Decomposition (`03_Cost_Engine` & `04_Reconciliation`)
Inspect the automated calculation layers before relying on management outputs:
1. **Baseline Cost Verification (`03_Cost_Engine`):** Review the recalculated standard landed cost per SKU to catch missing duty, freight, or local port assumptions in your original pricing sheet.
2. **Variance & Deduction Reconciliation (`04_Reconciliation`):** Audit actual per-unit landed costs, driver-by-driver variance attribution (FX vs. Freight vs. Duty vs. Port), normalized retailer deduction buckets, and automated recovery flags.
3. **Zero-Residual Integrity Check:** Confirm that unmapped code warnings (`CLAIM-UNKNOWN`) are resolved and the variance reconciliation residual equals zero within rounding policy.

### Step 4: Prioritize Chargeback Disputes & Repricing Actions (`05_Management_Summary`)
Turn reconciled financial variances into commercial decisions:
- Inspect the **SKU Margin Bridge** for products suffering severe erosion (for example, an illustrative SKU dropping from a `35% Book Gross Margin` down to a `24% Net Effective Margin`).
- Review the **Dispute Recovery Queue**, assign an account manager or logistics owner, compile proof-of-delivery (POD) or buyer email evidence, and track claim recovery status through resolution.

> **Browser Demo vs. Workbook Workflow Note:** In the [Browser Demo](https://hyvoid.github.io/landed-cost-calculator-retail-deduction-excel/), you can walk through a guided, representative version of **Steps 3 and 4** using sample shipment and deduction inputs to see how the variance decomposition and margin bridge respond. Full rule customization (**Step 1**), multi-row ERP/remittance batch paste-in (**Step 2**), repeatable monthly close files, and complete dispute queues require the **Full Excel Workbook (`.xlsx`)**.

---

## The Business Logic & Methodology

PCRA combines five complementary analytical disciplines—**landed-cost reconstruction, unit-cost allocation, variance decomposition, deduction classification, and margin-bridge analysis**—so each layer controls a distinct commercial failure mode.

- **Landed-cost reconstruction** establishes an independent baseline from purchase and import cost rules rather than assuming a historical spreadsheet figure is complete.
- **Unit-cost allocation** translates container- and shipment-level invoices onto verified received quantities so logistics costs become comparable with SKU-level unit economics.
- **Variance decomposition** separates a headline cost overrun into explicit operational and currency drivers, enforced by an arithmetic reconciliation residual check.
- **Deduction classification** adds a commercial-control layer between accounting write-offs and claim disputes, distinguishing agreed trading terms from potentially recoverable compliance penalties.
- **Margin-bridge analysis** connects operational variances and retail remittance deductions directly to SKU viability, showing leadership whether to reprice, renegotiate, fix DIFOT execution, or lodge a dispute.

### The Industry Logic Behind Import Landed Costing & Retail Deductions (and 3 Costly Blind Spots)

> **Core Operational Principle:** In offshore import and wholesale retail distribution, factory FOB price is only the starting line—and departmental spreadsheets that reconcile cleanly in isolation routinely mask severe SKU-level margin erosion when combined.

A commercial quote is typically built months in advance using a budgeted exchange rate and estimated ocean freight. By the time goods clear customs and reach retail distribution centers, actual freight surcharges, tariff duties, port handling fees, domestic drayage, and post-delivery retailer deductions arrive weeks apart across freight forwarders, customs brokers, warehouse teams, and accounts receivable. Because those records rarely live in the same system, three recurring blind spots emerge:

#### 1. The "Unverified Standard Baseline" Blind Spot
- **What happens in practice:** A commercial team keeps a SKU's wholesale price unchanged because the ERP or purchasing sheet shows an acceptable standard margin.
- **Why the common approach fails:** A historical book landed-cost cell is treated as verified fact even when port drayage, customs entry charges, or updated duty rates were omitted from the original formula.
- **The consequence:** Understated baselines silently flow into wholesale price lists, causing teams to underprice SKUs before a single container even sails.
- **How PCRA addresses it:** `03_Cost_Engine` independently recalculates expected landed cost per PO and SKU from configured FX, FOB, freight, duty, and local charge rules, flagging material baseline gaps before pricing reviews.

#### 2. The "Blended Cost Overrun" Blind Spot
- **What happens in practice:** Total shipment costs exceed budget, so leadership asks logistics to renegotiate ocean freight rates.
- **Why the common approach fails:** A single total variance figure quantifies the financial outcome, not its root cause—lumping currency depreciation, tariff shifts, port detention, and freight spikes into one number.
- **The consequence:** Teams chase the wrong cost owner (blaming forwarders for an unhedged FX move, or blaming FX for domestic drayage inflation) while real margin leaks persist.
- **How PCRA addresses it:** `04_Reconciliation` decomposes total variance into explicit **FX, ocean freight, customs duty, and port/drayage** drivers and validates that all mapped components reconcile to the total with zero unexplained residual.

#### 3. The "35% Book Margin vs. 24% Net Effective Margin" Illusion (Undifferentiated Retail Deductions)
- **What happens in practice:** Sales reports show a healthy illustrative **35% Book Gross Margin**, while Accounts Receivable either writes off all retailer remittance deductions as routine "cost of doing business" or wastes staff hours disputing non-recoverable contractual rebates.
- **Why the common approach fails:** Raw retailer remittance codes mix agreed commercial rebates (trading terms, co-op funding) with disputable supply-chain penalties (DIFOT/OTIF late fines, shortage claims, carton compliance charges) across different naming conventions per retail chain.
- **The consequence:** Once actual landed-cost overruns and unrecovered compliance deductions are bridged together, that "healthy" **35% book margin SKU can collapse to an illustrative 24% net effective margin**—fundamentally changing whether the product should be repriced, disputed, or ranged.
- **How PCRA addresses it:** `01_Rules_Mapping` normalizes **Retailer + Raw Code** pairs into standardized commercial buckets with recoverability flags, action owners, and POD evidence checklists, while `05_Management_Summary` bridges Book Gross Margin $\rightarrow$ Realized Landed Margin $\rightarrow$ Net Effective Margin.

### Why Understanding the Margin Bridge Is Easy — But Applying It Yourself Breaks Down

In principle, bridging PO estimates to actual landed costs and retail deductions sounds like straightforward arithmetic. In day-to-day wholesale operations, maintaining that bridge in an ad-hoc spreadsheet breaks down because multiple operational variables move out of sync:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Budget vs. Realized FX Timing** | Quotes are locked at a budgeted FX rate months before supplier settlement, and manual re-conversions blur currency impact with supplier or freight changes. | `Table_FX` tracks budget vs. actual rates centrally, and `04_Reconciliation` isolates FX variance explicitly from operational cost overruns. |
| **Container-Level Bills vs. Received SKU Quantities** | Ocean freight, THC, and drayage arrive as lump-sum container invoices that must be allocated across actual received units—which often differ from ordered PO quantities. | `02_Source_Data` links PO estimates to actual logistics invoices and verified received quantities so `04_Reconciliation` computes consistent per-unit realized costs. |
| **Staggered Document Arrival Across Teams** | POs, customs entries, drayage bills, and retail remittance advices arrive weeks apart across purchasing, logistics, and AR, causing broken VLOOKUPs or dropped rows. | A one-way 5-sheet architecture separates raw source intake (`02_Source_Data`) from dynamic-array calculation layers (`03_Cost_Engine`, `04_Reconciliation`) while preserving document reference IDs. |
| **Multi-Retailer Cryptic Deduction Codes** | Woolworths, Coles, ALDI, Kmart, and Big W each use different remittance codes; manual sorting hides new codes or mixes rebates with fines. | Composite `Retailer + Raw Code` normalization via `XLOOKUP` maps known codes to standard categories and surfaces unmapped codes explicitly as `CLAIM-UNKNOWN`. |
| **Reconciliation Drift & Silent Formula Gaps** | Adding a new charge line or overwriting a formula cell in an ad-hoc sheet creates silent mismatches between component variances and total P&L impact. | Built-in zero-residual variance checks and validation status flags surface missing charges, unmatched PO keys, or obstructed dynamic-array ranges before executive reporting. |
| **Dispute Prioritization vs. Low-Value Noise** | AR teams either ignore small-to-medium compliance fines or spend hours chasing deductions without knowing which documents (POD, ASN, buyer email) are needed. | Configurable dollar thresholds (`Param_Tol_Deduct`), recoverability flags, owner assignments, and evidence checklists generate a prioritized dispute queue in `05_Management_Summary`. |

### Disconnected Import Spreadsheets vs. This Workbook

| Real-World Challenge | Disconnected ERP Exports & Ad-Hoc Cost Sheets | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Verifying Standard Landed Cost Baselines** | Omitted port fees or outdated duty calculations flow silently into wholesale price lists and margin reports. | Independently recalculates expected landed cost by PO and SKU in `03_Cost_Engine`, flagging understated baselines prior to pricing review. |
| **Allocating Post-PO Freight & Customs Charges** | Container freight, customs duty, and local drayage invoices arrive late and get booked to lump-sum overhead accounts. | Allocates actual shipment-level logistics and customs charges across received unit quantities down to the SKU level in `04_Reconciliation`. |
| **Explaining FX vs. Freight Margin Overruns** | Finance teams see a total cost overrun but cannot cleanly separate currency depreciation from freight forwarder rate hikes. | Decomposes landed cost variance by explicit driver (**FX movement, ocean freight, customs duty, port handling/drayage**) with a residual reconciliation check. |
| **Auditing Multi-Retailer Remittance Statements** | Cryptic remittance codes across Woolworths, Coles, ALDI, Kmart, and Big W prevent cross-account leakage analysis. | Normalizes retailer-specific deduction codes into structured buckets via `01_Rules_Mapping` and flags unmapped codes for immediate classification. |
| **Recovering Disputable Retail Chargebacks** | Disputable DIFOT fines and shortage claims sit buried inside promotional rebate deductions, leaving recoverable cash unexamined. | Applies configurable dollar thresholds, recoverability flags, owner assignments, and evidence checklists to build an actionable dispute queue. |
| **Reporting True SKU Profitability to Leadership** | Management relies on a single headline Gross Margin % that masks supply chain overruns and retail compliance leakage. | Generates an end-to-end **SKU Margin Bridge** (`Book Gross Margin` $\rightarrow$ `Realized Landed Margin` $\rightarrow$ `Net Effective Margin`) in `05_Management_Summary`. |

---

## Who This Tool Is Built For & Supported Scenarios

### Target Roles & Workflows

- **Importers, Wholesalers & FMCG Brand Operators:** Gain visibility over offshore unit economics—verifying true arrival costs from overseas factories through Australian port clearance and domestic delivery.
- **Cost Accountants, Financial Controllers & Commercial FP&A Teams:** Standardize month-end **PO-to-actual landed cost reconciliations**, isolate FX variance from logistics overruns, and maintain document-level traceability without manual spreadsheet patching.
- **National Account Managers (NAMs) & Retail Commercial Leads:** Enter retailer range reviews with SKU-level clarity on how trading terms, promotional rebates, and compliance penalties affect net profitability across **Woolworths, Coles, ALDI, Kmart, and Big W**.
- **Accounts Receivable (AR) & Deduction Recovery Specialists:** Convert raw retailer remittance exports into a prioritized **chargeback dispute queue**, focusing recovery effort on high-value compliance fines and shortage claims supported by delivery evidence.
- **Supply Chain, Logistics & Procurement Analysts:** Audit freight forwarder bills, customs duty assessments, and port drayage charges per received unit to spot container utilization issues or logistics rate inflation.

### Supported Import & Retail Scenarios

1. **Australian Supermarket & Department Store Deduction Auditing (Woolworths, Coles, ALDI, Kmart, Big W):** Map `Retailer + Deduction Code` pairs in `01_Rules_Mapping` to separate agreed contractual trading terms, promotional co-op funding, and ullage allowances from disputable DIFOT/OTIF delivery penalties and carton/labeling compliance fines.
2. **Container-Level Ocean Freight, Customs Duty & FX Variance Decomposition:** When an overseas PO is priced months ahead at a budgeted exchange rate and estimated container rate, but clears customs under currency swings, peak-season congestion surcharges, or port detention fees, `04_Reconciliation` isolates currency impact versus logistics inflation to guide FX hedging or forwarder renegotiations.
3. **Wholesale Price-Increase Justification & Range Review Preparation:** Replace generic claims of "rising supply chain costs" with auditable, component-level landed cost evidence (FOB, FX, ocean freight, duty, local port handling) during retail buyer negotiations—or identify chronically margin-negative SKUs that require repricing, re-engineering, or delisting.

### Operational Scope & Governance Boundaries

- **Supported scope:** Offshore procurement, ocean freight, Australian import clearance, local port drayage, and wholesale distribution into retail accounts with structured remittance deductions.
- **Jurisdiction adaptation note:** The default rules and terminology are tailored to Australian import clearance (DAFF/ABF) and Australian national retailers. Teams operating in other jurisdictions can adapt the currency, duty, and retailer mapping tables in `01_Rules_Mapping`, provided local customs valuation, tariff/FTA rules, and indirect tax (GST/VAT) treatments are verified separately.
- **Out-of-scope disclaimer:** PCRA is an analytical decision-support framework and cost-reconciliation workbook—**not** a transactional ERP, statutory general ledger, licensed customs brokerage filing system, tax advisory service, or automated retailer dispute portal. It does not independently verify third-party freight invoices, establish legal entitlement to recover a retail deduction, or lodge claims with retail buyers. Output accuracy depends strictly on user-supplied source records, code mappings, and parameter assumptions.

---

## Technical Details

<details>
<summary>For technical reviewers, Excel practitioners, and collaborators</summary>

### Workbook Architecture

The Excel design uses five sheets and a one-way flow from configuration and source data to calculations and management outputs.

| Sheet | Role | Main inputs or outputs |
|---|---|---|
| `01_Rules_Mapping` | Parameter and mapping control | Base currency, reporting period, budget/actual FX rates, tolerances, duty mappings, retailer deduction mappings, validation lists |
| `02_Source_Data` | Source-data intake | PO and estimated costs; shipment freight, duty, port charges and received quantity; retailer invoices, billed quantities, and deductions |
| `03_Cost_Engine` | Landed-cost recalculation | Recalculated FOB value, standard duty, landed cost, baseline variance, audit status |
| `04_Reconciliation` | Cost variance and deduction review | Actual landed cost per unit, total variance, variance components, normalized deduction category, recovery flag, status, evidence guidance |
| `05_Management_Summary` | Decision view | Net sales, margin stages, margin erosion, high-impact SKU exceptions, retailer deduction and recovery summaries |

```text
01_Rules_Mapping -------+
   | parameters/rules   | validation and lookups
   v                    v
02_Source_Data ------> 03_Cost_Engine
   |                         | recalculated baseline
   +---------------------+---+
                         v
                 04_Reconciliation
                  | variance + claims
                  v
                05_Management_Summary
```

**Core data groups**

- `Table_FX`: currency code, budget FX rate, actual FX rate, and calculated FX movement.
- `Table_Duty`: category, HS-code prefix, default duty rate, and FTA duty rate.
- `Table_Deductions`: retailer, raw deduction code, normalized category, commercial classification, recoverability flag, action owner, and required evidence.
- `Table_PO_Est`: PO/SKU identity, ordered quantity, currency, FOB unit price, estimated freight, estimated duty rate, estimated other landed cost, and book landed cost.
- `Table_Actual_Logistics`: PO/shipment reference, actual freight, duty, port/drayage costs, and received quantity.
- `Table_Retail_Deductions`: retailer invoice and deduction records, including raw codes and amounts.

The source design documents 29 input fields (`In-01` to `In-29`) and 21 key outputs (`Out-01` to `Out-21`). The output layer depends on the parameter mappings and source data; the summary depends on the cost engine and reconciliation results.

### Browser Demo Technical Scope

The GitHub Pages [Browser Demo](https://hyvoid.github.io/landed-cost-calculator-retail-deduction-excel/) is a lightweight client-side walkthrough built to demonstrate the core landed-cost variance decomposition, deduction classification concept, and margin bridge visualization on sample scenarios. It intentionally omits the full 5-sheet Excel data model, multi-thousand-row batch intake, editable lookup dictionaries, dynamic-array audit controls, and local workbook persistence provided by the `.xlsx` edition.

### Analytical Traps & Formula Logic

#### Trap 1 — Treating the existing landed-cost figure as verified

1. **Decision:** Keep a SKU's current selling price because the workbook shows an acceptable margin.
2. **Hidden assumption:** The book landed cost includes every relevant component and uses the correct conversion basis.
3. **How the recommendation changes:** A recalculated baseline may expose omitted freight, duty, or local charges. A margin that looked acceptable may need repricing or a cost-model correction.
4. **Why the original reasoning fails:** A historical cell value is not evidence that its underlying calculation is complete.
5. **Corrected approach:** Recalculate the standard cost from the mapped currency rate, FOB price, estimated freight, estimated duty, and other landed charges; compare it with the recorded book cost.
6. **Decision outcome:** Escalate material differences before using the baseline for pricing or performance evaluation.

<details>
<summary>Formula reference — landed-cost baseline</summary>

Illustrative business logic:

```text
Recalculated FOB (base currency) = FOB unit price * selected FX rate
Recalculated duty = recalculated FOB * applicable duty rate
Recalculated landed cost per unit
  = recalculated FOB + estimated freight per unit
    + recalculated duty + estimated other landed cost
Baseline variance = recalculated landed cost - book landed cost
```

The source design uses `XLOOKUP`, `LET`, `FILTER`, and dynamic-array outputs to apply the mappings and extend calculations across populated records. The exact tax base and duty treatment must be confirmed for the applicable goods and customs entry.

</details>

#### Trap 2 — Treating the total cost overrun as a root cause

1. **Decision:** Ask the logistics team to reduce freight because total landed cost exceeded the estimate.
2. **Hidden assumption:** Freight is the main driver of the variance.
3. **How the recommendation changes:** The difference may instead be driven by exchange rates, duty, port/drayage charges, quantity mismatches, or more than one factor.
4. **Why the original reasoning fails:** A total variance quantifies the outcome, not its cause.
5. **Corrected approach:** Compare actual unit costs with the expected basis, calculate the available variance components, and check that their sum reconciles to the total.
6. **Decision outcome:** Assign investigation to the most plausible cost owner, while keeping unresolved or unmapped differences visible.

<details>
<summary>Formula reference — variance reconciliation</summary>

```text
Total cost variance
  = (actual landed cost per unit - expected landed cost per unit)
    * actual received quantity

Freight variance = (actual freight per unit - estimated freight per unit)
                   * actual received quantity
Duty variance    = (actual duty per unit - expected duty per unit)
                   * actual received quantity
FX variance      = FOB amount * (actual FX rate - budget FX rate)
                   * actual received quantity
Port variance    = (actual port cost per unit - estimated other landed cost)
                   * actual received quantity

Residual = total variance - sum of mapped variance components
```

A residual of zero is a useful internal arithmetic check, not proof that every source value or attribution is economically correct. The source specification's current price-variance example reuses the same FOB value for both actual and expected price, which makes that component zero by construction. A genuine purchase-price variance requires a distinct expected FOB price or a documented price-adjustment field. The component logic should be validated before the model is used for formal reporting.

</details>

#### Trap 3 — Treating every retailer deduction as either a loss or a recoverable claim

1. **Decision:** Write off all deductions—or pursue every deduction as a claim.
2. **Hidden assumption:** All deduction codes have the same contractual status and evidence requirements.
3. **How the recommendation changes:** A contractual rebate may be a normal commercial cost, while a delivery-compliance fine may warrant investigation if the delivery record contradicts the claim.
4. **Why the original reasoning fails:** A raw code or amount alone does not establish commercial classification or recovery entitlement.
5. **Corrected approach:** Normalize the retailer/code pair, apply a reviewed recoverability flag, identify the owner and required evidence, and prioritize high-value items.
6. **Decision outcome:** Focus effort on claims with a plausible basis and sufficient supporting documentation; leave unknown codes visibly unresolved.

<details>
<summary>Formula reference — deduction mapping and prioritization</summary>

The source design builds a normalized lookup key from the retailer name and raw code, then uses `XLOOKUP` to retrieve the deduction category, recoverability flag, and evidence guidance. Unknown codes return an explicit unknown status rather than being silently treated as a confirmed category. A threshold such as `Param_Tol_Deduct` can place qualifying flagged deductions in a priority review pool.

</details>

### Example Scenario

The following is an **illustrative calculation**, not a claim about a tested customer transaction.

Assume one SKU has these per-unit inputs:

| Item | Amount |
|---|---:|
| FOB unit price | US$10.00 |
| Budget FX rate | A$1.50 per US$1 |
| Estimated freight per unit | A$1.20 |
| Estimated other landed cost per unit | A$0.60 |
| Estimated duty rate | 5% |
| Actual freight per unit | A$1.60 |
| Actual duty per unit (from clearance records) | A$0.85 |
| Actual port/drayage per unit | A$0.90 |
| Actual FX rate | A$1.55 per US$1 |
| Received quantity | 1,000 units |

Using the budget FX rate, the FOB baseline is A$15.00 per unit. At a 5% duty rate on that FOB basis, estimated duty is A$0.75. Estimated landed cost is therefore A$17.55 per unit. If the actual FOB is still US$10.00, its conversion at A$1.55 gives A$15.50; adding actual freight, duty, and port/drayage gives A$18.85 per unit.

The indicative difference is A$1.30 per unit, or A$1,300 across 1,000 units. This is enough to exceed an example absolute variance threshold of A$500, so the batch should be investigated. The FX movement contributes A$0.50 per unit under these assumptions; freight is A$0.40 above estimate, duty is A$0.10 above the estimated amount, and port/drayage is A$0.30 above estimate. Those components sum to A$1.30 per unit.

The practical recommendation is to verify the customs valuation and duty basis, reconcile the freight invoice and local charges, and confirm whether the received quantity is the correct allocation denominator. Only after the cost bridge reconciles should the team decide whether to reprice, update future estimates, or challenge a supplier or logistics charge.

### Formula Reference

<details>
<summary>FX controls and risk flagging</summary>

**Purpose:** Compare budget and actual conversion rates and flag movements beyond the configured tolerance.

```excel
=D15:D20-C15:C20
```

The design calculates percentage movement relative to the budget rate and compares it with `Param_Tol_Pct`. Check for a zero or blank budget rate before using a percentage calculation; a production implementation should return a clear validation status rather than an unexplained divide-by-zero result.

</details>

<details>
<summary>Source validation and dynamic lists</summary>

**Purpose:** Identify incomplete or invalid input rows and keep dropdown lists synchronized with the mappings.

```excel
=SORT(UNIQUE(FILTER(A15:A20,A15:A20<>"")))
```

The design also uses `FILTER` to select populated records, `UNIQUE` to build distinct lists, `TRIM`/`UPPER` to normalize lookup keys, and `XLOOKUP` to retrieve mapped values. Dynamic-array spill ranges must remain unobstructed.

</details>

<details>
<summary>Management margin bridge</summary>

**Purpose:** Show how the headline margin changes as landed-cost variance and retailer deductions are incorporated.

```text
Net sales = gross billed revenue - contractual rebates
Book gross margin = net sales - standard landed cost
Realized margin = book gross margin - landed-cost variance
Net effective profit = realized margin - non-rebate deductions
Net effective margin = net effective profit / net sales
Margin erosion = book gross margin rate - net effective margin rate
```

The workbook specification groups non-`REB` deduction categories together as non-rebate deductions in its summary logic. That classification should be reviewed against the actual commercial dictionary before treating the result as a final accounting margin.

</details>

### Validation Rules

| Field or area | Rule | Expected behavior when invalid |
|---|---|---|
| PO number and SKU | Required identifiers; use consistent text formatting | Flag incomplete records; do not assume an unmatched row is reconciled |
| PO quantity and received quantity | Must be positive for per-unit allocations | Investigate zero or negative quantities before interpreting unit costs |
| Currency code | Must match a configured currency in `Table_FX` | Review the unmapped currency; do not rely on a fallback rate |
| Budget and actual FX rates | Must be numeric and valid for the period | Correct the rate and recheck dependent calculations |
| Duty rate and HS/category mapping | Must match the applicable goods and customs treatment | Verify classification and applicable tariff/FTA eligibility |
| PO-to-logistics link | PO reference must match the source PO key | Resolve unmatched or duplicate records before cost comparison |
| Retailer + raw deduction code | Must map to a reviewed internal category | Keep `CLAIM-UNKNOWN` / pending review visible and update the dictionary |
| Recoverability flag | Must be reviewed; `Y`, `N`, or pending values have different meanings | Do not equate a flag with a legal entitlement to recover |
| Dynamic-array output ranges | Spill cells must be empty and not manually overwritten | Clear obstructing cells if `#SPILL!` appears |
| Variance reconciliation | Residual should reconcile to zero within the defined rounding policy | Investigate missing costs, inconsistent bases, or incorrect allocations |
| Margin calculations | Net sales must be non-zero for meaningful margin rates | Return a controlled blank/zero or warning rather than interpret a zero-denominator result |

### Operating Requirements and Known Boundaries

- **Excel version:** Microsoft 365 or Excel 2021+ is required for functions such as `FILTER`, `XLOOKUP`, `SORT`, `UNIQUE`, `LET`, `HSTACK`, `BYROW`, `LAMBDA`, and `CHOOSEROWS`. Older Excel versions may show `_xlfn.` errors or fail to calculate the model.
- **No VBA dependency:** The workbook design is formula-driven and does not require VBA macros.
- **Data scale:** The source manual recommends keeping PO rows to about 10,000 per reporting period and logistics/deduction records to about 50,000. It describes 100,000 rows as an upper compatibility boundary, with separate period files recommended beyond that scale. Actual performance depends on workbook implementation and hardware.
- **Input handling:** Paste values into designated source-data areas. Do not overwrite formula outputs or obstruct dynamic-array spill ranges.
- **Collaboration:** For large imports, use one editor at a time and save after validation to reduce concurrent-edit conflicts.
- **Australian focus:** The model is designed around offshore procurement, ocean freight, Australian import clearance, and Australian retail distribution. Duty valuation, tariff classification, FTA eligibility, GST treatment, and other tax/customs requirements must be confirmed for the actual transaction. Adapt the model before using it for jurisdictions with different valuation or tax bases.
- **Decision-support boundary:** PCRA does not replace accounting records, an ERP, customs advice, tax advice, or formal retailer dispute procedures. It does not independently verify evidence or guarantee recovery.

### Troubleshooting

| Symptom | Likely cause | First response |
|---|---|---|
| `#SPILL!` | A value or note blocks the dynamic-array output range | Clear the obstructing cell without deleting the formula anchor |
| Changes do not recalculate | Excel calculation mode is set to Manual | Switch calculation to Automatic or press `F9` |
| `CLAIM-UNKNOWN` or `#N/A` | Retailer/code pair is missing from the mapping table | Add and review the new mapping in `01_Rules_Mapping` |
| `####` in amount cells | Column width is too narrow | Auto-fit the column width |
| Non-zero variance residual | Missing charge, quantity mismatch, or inconsistent allocation basis | Check source invoices, received quantity, and each variance component |

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below.

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the product issue form](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel/issues) *(use the **Report a bug** issue form in this repository and include the tool/workbook version, affected workflow area, expected vs. actual result, and reproducible steps)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

_Privacy & data handling reminder: Please use synthetic or adequately de-identified examples only. Do not publish raw workbooks, source ERP exports, retailer remittance files, supplier/customer contracts, customs documents, shipment records, proof-of-delivery (POD) documents, actual deduction codes tied to counterparties, SKU margins, credentials, or personal information in public GitHub issues or discussions. For the browser demo, do not infer data storage, transmission, or retention behavior from the user interface alone—check the current implementation before testing and use synthetic data whenever uncertain._

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Theseus Workshop Product Page](https://theseusworkshop.com/l/nakbxr?utm_source=github&utm_medium=GitHub%20README)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

Explore adjacent workbooks in the Theseus Workshop catalog that support related stages of cross-border sourcing, logistics costing, wholesale pricing, and cash management:

- **[b2b-pricing-landed-cost-excel-model](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model)** — Calculate SKU-level landed costs, cost-to-serve, and pocket-margin price waterfalls to simulate cross-border wholesale profitability.
- **[Multi-Currency-Trade-Financial-Analyzer](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer)** — Measure multi-currency trade profitability across cross-border operations after currency effects.
- **[freight-forwarder-job-costing-excel](https://github.com/HyVoid/freight-forwarder-job-costing-excel)** — Measure booking-level freight profitability by reconciling revenue, COGS, bank fees, and container costs across mixed-currency transactions.
- **[cross-entity-logistics-console](https://github.com/HyVoid/cross-entity-logistics-console)** — Consolidate customs clearance and fleet execution data into a single container-level profitability view.
- **[food-manufacturing-cost-calculator-excel](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel)** — Allocate factory labor, utilities, overhead, and material costs to every SKU for true unit manufacturing economics.
- **[ecommerce-profit-calculator-excel](https://github.com/HyVoid/ecommerce-profit-calculator-excel)** — Reconstruct true order-level profitability by reconciling sales payouts, shipping costs, payment fees, and marketplace commissions across multi-channel e-commerce operations.
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Forecast future liquidity under changing operational, purchasing, and financial assumptions.

---

## License

The documentation and browser demo files hosted in this GitHub repository are licensed under the **Apache License 2.0**. See the [Apache License 2.0 text](https://www.apache.org/licenses/LICENSE-2.0) for the full license terms.

*Note on commercial workbook scope:* The paid **Full Excel Workbook (`.xlsx`)** distributed through Theseus Workshop is a separate commercial deliverable governed by its applicable purchase and usage terms on the product page rather than the repository's Apache 2.0 license.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your import costing and margin reconciliation clearer, smoother, and more rewarding.
