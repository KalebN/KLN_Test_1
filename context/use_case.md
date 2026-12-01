Information for Vendors \| November 2026

## Contents

1.  [[Purpose]{.underline}](#purpose)

2.  [[Exercise Overview]{.underline}](#exercise-overview)

3.  [[Ground Rules]{.underline}](#ground-rules)

4.  [[Data]{.underline}](#data)

5.  [[Accessing the Data]{.underline}](#accessing-the-data)

6.  [[Architecture]{.underline}](#sec_arch)

7.  [[Metrics]{.underline}](#metrics)

8.  [[Operational Reporting]{.underline}](#operational-reporting)

9.  [[What to Deliver]{.underline}](#what-to-deliver)

10. [[Timeline]{.underline}](#timeline)

11. [[Evaluation]{.underline}](#sec_eval)

12. [[Questions & Contacts]{.underline}](#questions-contacts)

# 1. Purpose

Demonstrate that your semantic layer product works well with Amway data
modeled in a star schema, using two Amway business metrics and an
operational reporting use case.

# 2. Exercise Overview

Using an Amway GCP project, accessed via a Service Account, you will:

-   Model the provided fact and dimension tables (star schema) in your
    semantic layer.

-   Define the Repeat Buyer and Renewal Rate metrics in the semantic
    layer ([[Section 7]{.underline}](#metrics)).

-   Build a Tableau report on top of the semantic layer displaying the
    metrics.

-   Enable conversational (natural-language) analytics so analysts can
    produce the metrics across a mix of dimensions.

-   Deliver the operational reporting use case ([[Section
    8]{.underline}](#operational-reporting)).

# 3. Ground Rules

-   All work is performed on an Amway GCP project. Credential to access
    the project via a service account will be shared on Monday, Nov
    30^th^.

-   The data is scrambled. Values will not reflect actual Amway business
    results.

-   Treat the data as confidential. We will use it only for this
    exercise and then delete it, when the exercise ends.

# 4. Data

The exercise uses two data sets:

-   *Accounts:* Account data represents information about the people
    within Amway's business. Each account can be one of a variety of
    types.

-   *Orders:* Order data represents purchased products made by accounts.

Here is some additional context about each of these:

## 1. Grain, and facts vs. dimensions

  -----------------------------------------------------------------------------------
  **Domain**   **Table**              **Type**    **Grain**
  ------------ ---------------------- ----------- -----------------------------------
  Account      dim_account            Dimension   Account version (affiliate_id,
                                      (SCD2)      account_id, valid_from_ts)

  Account      dim_party              Dimension   Party profile version
                                      (SCD2)      (ssr_party_id, valid_from_ts)

  Account      dim_party_name         Dimension   Name version (ssr_party_id,
                                      (SCD2)      name_type_cd, name_rank,
                                                  valid_from_ts)

  Account      dim_party_address,     Dimension   Contact version (ssr_party_id,
               dim_party_email,       (SCD2)      comm_usg_typ_cd, valid_from_ts)
               dim_party_phone                    

  Account      bridge_account_party   Link        Current account--party pair
                                                  (affiliate_id, account_id,
                                                  ssr_party_id)

  Order        fct_order              Fact        Order

  Order        fct_order_lines        Fact        Order × line

  Order        fct_adjustment         Fact        Order × adjustment (line or order
                                                  level)

  Order        fct_payment            Fact        Order × payment or refund

  Order        fct_shipment           Fact        Order × line × fulfillment
  -----------------------------------------------------------------------------------

## 2. Keys and joins 

-   **Account keys:** accounts use (affiliate_id, account_id). Parties
    use ssr_party_id. party_key is the surrogate of one party version
    (ssr_party_id, valid_from_ts), not the party id.

-   **Order keys:** orders use order_key, which is
    country_cd-salesOrderId-source_system_cd. Order IDs are unique only
    within a market. Child tables join to fct_order on order_key.

-   **Account to order:** 29.2M Japan + Korea orders joined to
    dim_account on affiliate + order_for_account_id with the order time
    inside the validity window: only 1,353 had no match (99.995%). Two
    details: affiliate_cd is STRING (\'070\') vs affiliate_id INT64, and
    since dim_account is SCD2 the join needs the validity window or
    is_current.

## 3. Date range and markets

-   Account: events after 2016-01-01 for 26 affiliates (10, 30, 40 \...
    570), listed in includes/account_constants.js.

-   Order: Japan (affiliate 070) since 2018-12, plus Korea (180) from
    2018-12, which is the first landing partition.

# 5. Accessing the Data

Amway to provide a service account on Monday, Nov 30^th^ to access the
amw-semantic-layer-poc-dev GCP project. The scrambled Account Master and
Orders data will reside in BQ tables.

# 6. Architecture

![](media/image1.png){width="5.395833333333333in" height="6.5in"}

# 7. Metrics

[[↑ Back to Exercise Overview]{.underline}](#exercise-overview)

  ----------------------------------------------------------------------------
                   **Renewal Rate**              **Repeat Buyer**
  ---------------- ----------------------------- -----------------------------
  **Definition**   Share of ABOs eligible for    An account that was a buyer
                   renewal who actually renewed  in 2 or more of the last 3
                   their accounts.               months, including the
                                                 reporting month.

  **Formula**      ABOs renewed ÷ ABOs eligible  Count of accounts that meet
                   for renewal                   the repeat buyer definition
                                                 in the reporting month

  **Key terms**    Eligible: an active ABO at    Buyer: an account that made a
                   the end of the performance    purchase in the month.
                   year being renewed. Renewed:  
                   the ABO renewed for the       
                   current renewal period. Grace 
                   period: months after          
                   expiration during which an    
                   ABO can still renew.          

  **Time logic**   Monthly. Japan and Korea      Monthly, on a rolling 3-month
                   renew annually on the         window (reporting month plus
                   performance year (ends in     the prior 2 months).
                   August), with a 3-month grace 
                   period after expiration.      
  ----------------------------------------------------------------------------

Notes:

-   Expected results are not being provided. Vendors are expected to
    arrive at the correct values independently.

-   Each metric should be available by market, month, and account type
    (vendors are encouraged to provide additional dimensions if they
    desire to do so)

# 8. Operational Reporting

[[↑ Back to Exercise Overview]{.underline}](#exercise-overview)

Information pertaining to the content of this report will be provided in
the Kickoff meetings.

# 9. What to Deliver

-   A walkthrough or demo of what you produced and how you produced it,
    including how you used the data to arrive at the metrics.

-   Ideally, your semantic model definitions and Tableau workbook. If
    you have reservations about sharing these, a clear explanation of
    what you built is sufficient.

# 10. Timeline

**11/16 -- 11/25:** Complete the star schemas and the exercise
deliverable for the vendors; target sending to vendors on Nov 25th or
sooner

**11/30 -- 12/4:** Vendors complete the exercise

**12/7 -- 12/9:** Vendors share their results

# 12. Questions & Contacts

-   Amway point of contact: Robby Hoekstra (<robby.hoekstra@amway.com>)
    (also include Sayan Chakraborty (<sayan.chakraborty@amway.com>) and
    Ken Popkin (<ken.popkin@amway.com>)

-   There is no cutoff for questions.

-   All questions and answers will be shared with all vendors.
