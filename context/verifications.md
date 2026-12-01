# Verifications

- 2026-11-30 — Account-to-order join confirmed: `dim_account.affiliate_id` = `fct_order.affiliate_cd` (STRING, cast to INT64) and `dim_account.account_id` = `fct_order.ordering_account_id`, with the order time inside the SCD2 validity window. Replaces the ERD's "planned" link and settles which account is the buyer (ordering account, not volume account).
