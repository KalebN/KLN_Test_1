# Account & Order Analytics — initial SML model (v0.1)

First draft of the semantic model for the account/order exercise, built from the exercise document and its ERD before access to the data. It covers the two required metrics (Repeat Buyer, Renewal Rate) by market, month and account type, plus order activity across the five order facts. **Columns marked ASSUMED below must be checked against the real BigQuery schema before loading.**

## Inputs

- `context/Semantic_Layer_Exercise_Info_for_Vendors.docx` — original exercise document (use case, metric definitions, keys/joins, timeline).
- `context/use_case.md` — text extracted from the document (use case + metric definitions; the NLQs are implied by "metrics across a mix of dimensions").
- `context/erd_gold_layer.png` — ERD of the gold layer (account_mart, order_mart, common_mart).
- `context/build.yaml` — build parameters and assumed columns for this run.
- `context/verifications.md` — facts confirmed with the customer after the initial build.
- DDL — (not provided; schema access arrives with the service account on 11/30).
- Data profile — (not provided).
- Target warehouse — BigQuery, project `amw-semantic-layer-poc-dev`.

## Build parameters

- `unrelated_dimension_handling`: repeat
- `warehouse`: BigQuery
- `model_unique_name`: account_order_analytics
- `catalog_unique_name`: account_order_analytics_catalog
- `currency`: n/a (no monetary measures in v0)
- `time_window`: calendar + performance year (Sep–Aug)
- `use_cases_covered`: Repeat Buyer, Renewal Rate, order activity
- `use_cases_excluded`: Operational Reporting (spec pending kickoff); party, bonus and sponsor tables
- `semi_additive_default`: last non-empty over Date for the monthly snapshot datasets; sum for order facts

## Assumptions and decisions

- **ASSUMED columns (not in ERD):** `dim_account.account_type_cd`, `dim_account.account_status_cd`, `dim_account.expiration_dt`, and the code values `'ABO'` / `'ACTIVE'`. Used by `qds_account` and `qds_renewal_monthly`. Replace with real names on 11/30.
- **VERIFIED (2026-11-30): account-to-order join.** `dim_account.affiliate_id` + `account_id` join to `fct_order.affiliate_cd` + `ordering_account_id` (the ERD's "planned" link), so `ordering_account_id` is the buyer account. `affiliate_cd` (STRING, e.g. '070') is converted with `SAFE_CAST(... AS INT64)`. A malformed code then falls to the Unknown member instead of failing the query. See `context/verifications.md`.
- **No order-status filter** on purchases yet (TODO in `qds_repeat_buyer_monthly`); confirm which statuses count as a purchase.
- **Order month = `DATE(order_ts)`** in UTC. If `order_ts` is UTC, Japan/Korea (UTC+9) month boundaries shift. Verify and switch to `DATE(order_ts, 'Asia/Tokyo')` if needed.
- **SCD2 join resolved in query datasets, not model relationships.** AtScale relationships only join on equal keys. `qds_order_account` (narrow, one row per order) stamps the account version in effect at order time. Unmatched orders get `account_key = -1`, and `qds_account` adds a -1 Unknown member so order totals still match `fct_order`. Validity window is half-open `[valid_from_ts, valid_to_ts)` with NULL/open end handled by COALESCE.
- **Order facts reach Account/Market/Date via the Order Dimension** (embedded relationships), so the range join runs once rather than per child fact. Snapshot facts join Account/Market/Date directly. This relies on AtScale treating the dimension as conformed across these paths; verify in the first load.
- **Repeat Buyer:** account × reporting-month dataset; a buyer month = any order in the month; repeat = ≥2 buyer months in the reporting month + prior 2. Account type is taken as of month end (the latest version starting before month end).
- **Renewal Rate:** eligible = ABO, active, version valid at 31 Aug of the performance year, markets 070/180. Renewed by month M = version valid at end of M with `expiration_dt` > that 31 Aug. Rows are emitted for Sep, Oct and Nov (the 3-month grace period). At performance-year level the last-non-empty metric gives the final November rate.
- **Performance year** runs Sep–Aug and is labeled by its ending year (PY 2026 = Sep 2025–Aug 2026). Confirm the naming convention.
- **Date dimension** is generated in a query dataset (`GENERATE_DATE_ARRAY`, 2016–2027) because the gold layer has no date table. Monthly snapshot facts post on the first day of the month and join at `Day`.
- **Market names** are hard-coded from the doc (70 = Japan, 180 = Korea); other affiliates are labeled by code.
- **`is_unique_key` omitted everywhere** — no data profile to confirm uniqueness (Rule 16).
- **No monetary measures** — amount/PV/BV columns aren't in the ERD; only counts are modeled until the schema is visible.
- **Single connection** (`order_mart`) for the physical order tables; account/common marts are referenced fully-qualified inside query datasets.
- **Customer name kept out of logical names** (Rule 18); the GCP project id stays as-is because it is a physical identifier.

## Generation summary

- Datasets: 11 (6 query datasets: date, market, account, order→account map, repeat-buyer monthly, renewal monthly; 5 physical order facts)
- Dimensions: 4 (Date [time; Calendar + Performance Year hierarchies], Market, Account [SCD2, with point-in-time and current type], Order [embedded → Account, Market, Date])
- Base metrics: 11 (6 order counts/distinct, 3 repeat-buyer snapshot, 2 renewal snapshot)
- Calculated metrics: 3 (Renewal Rate, Repeat Buyer Rate, Lines per Order)
- Model relationships: 11; role-play: none (one conformed Date Dimension)
- Calculated columns: row counters on each order fact, `buyer_account_key` on `fct_order`
- Caveats: ASSUMED columns above; operational report not modeled; party/sponsor/bonus tables omitted; candidates for UDAs: `qds_order_account`, `qds_repeat_buyer_monthly`, `qds_renewal_monthly`.

## Reproducing this build

`context/` holds verbatim copies of every input used (the exercise document, extracted use-case text, ERD image and `build.yaml`). Re-running the generator with the same inputs and parameters should produce an equivalent model. Once the real DDL and a data profile are available, add them to `context/` and regenerate to replace the ASSUMED columns and set `is_unique_key` flags.
