/* =====================================================================
   agg.vw_sales_360 — ONE view for all Sales questions (Sales prompt, M_S_MARKET_KPI)
   RUN IN : test_wh. Reads test_landing wh with three-part names:
     [test_landing wh].[m_s_market_kpi].[V_TDA_ACT01_DET_REP_Volume_NR]
     [test_landing wh].[m_s_market_kpi].[v_ke30_mapped_demandpool_tda]
     [test_landing wh].[m_s_market_kpi].[v_customer_master_kna1_tda]
   If STEP 0 shows different schema / table names, Find & Replace these three names.

   >>> THE AGENT MUST ALWAYS FILTER Record_Type <<<
     Record_Type = 'PLAN'     : V_TDA_ACT01 — Actual, ABP, Estimate, OSP volume/NR, margin by location × segment × trade flow.
                                Use for plan / target / ABP / estimate / BPM / OSP questions and for overall or segment totals.
     Record_Type = 'INVOICE'  : V_KE30 — ACTUALS ONLY at invoice × material, with customer, sales org, plant, freight, cost, margin.
                                Use when the question names a customer, PAN, GST, city, CAM, sales org, material, invoice, TDC,
                                quality, dimension, plant, freight, cost or margin per customer. No plan figures here.
     Record_Type = 'CUSTOMER' : V_Customer_Master_KNA1 — one row per customer, no sales numbers, Month_Date is NULL.
                                Use for customer details, status, counts by zone / category / CAM / PAM, last sales date.
     Never sum across Record_Types (PLAN and INVOICE both contain actuals).
     Plan with customer/material detail is NOT available — say so and offer segment-level plan.

   Calculation rules:
     NR (or "Net Realisation") = NR per ton = SUM(<version>_NR_INR) / SUM(<version>_Volume_t). Never sum / average per-ton values.
     NR in crore = SUM(NR_INR) / 1e7.  Margin/ton = SUM(Margin_INR)/SUM(Actual_Volume_t); Margin % = SUM(Margin_INR)/SUM(Actual_NR_INR)*100.
     Total freight = SUM(Total_Freight_INR); breakup = Incoming + Outgoing + Stk_Differential + Handling; freight/ton = SUM(Total_Freight_INR)/SUM(Actual_Volume_t).
     GA cost/ton = SUM(GA_Cost_INR)/SUM(Actual_Volume_t). Total dispatch cost = Mfg cost + GA cost. Do not use Gross_Realisation unless asked.
     Period: latest / no period = Is_Last_Month = 1; current month = Is_Current_Month = 1 (provisional); YTD = Is_YTD = 1;
             FY26 = FY 'FY26' (Apr-2025..Mar-2026); Q1 Apr–Jun … Q4 Jan–Mar; H1 Apr–Sep; estimate / OSP only where Is_Estimate_Window = 1.
             Show Data_Status as a note when it is not 'Final'.
     DET = all trade flows; DE = Is_DE = 1. Top-customer lists: exclude Is_Internal_Customer = 1 (ask if not stated); ask Flat vs Long if not stated.
     Product names — ALWAYS search the *_Search columns (upper case, no spaces / hyphens / brackets / underscores):
       user text 'Tiscon Retail' / 'tiscon-retail' -> Sub_Segment_Search = 'TISCONRETAIL' (whole Tiscon Retail family: Retail, OE, PD, NINL, Imported FG).
       Only when the user writes the exact L6 name with the hyphen ('Tiscon - Retail') filter Product_Segment = 'Tiscon - Retail' (that single L6 segment).
       Otherwise: Product_Segment_Search LIKE '%<TEXT>%' first; if no rows, Sub_Segment_Search LIKE '%<TEXT>%'. Customers: Customer_Name_Search LIKE '%<UPPER TEXT>%'.
     Fabric text comparison is CASE-SENSITIVE: never compare raw Product_Segment / Sub_Segment / customer_name to user text.
     'Latest' / no period: Is_Last_Month = 1; if that returns no rows (data not yet loaded), use Is_Latest_Actual_Month = 1 and say which month.
     Customer codes are 10-digit with leading zeros (users may omit them).
   ===================================================================== */

/* STEP 0 (run separately in test_landing wh):
SELECT TABLE_SCHEMA, TABLE_NAME FROM INFORMATION_SCHEMA.TABLES
WHERE LOWER(TABLE_NAME) IN ('v_tda_act01_det_rep_volume_nr','v_ke30_mapped_demandpool_tda','v_customer_master_kna1_tda');
*/

IF NOT EXISTS (SELECT 1 FROM sys.schemas WHERE name = 'agg') EXEC(N'CREATE SCHEMA agg');
GO
DROP VIEW IF EXISTS agg.vw_sales_360;
GO
CREATE VIEW agg.vw_sales_360 AS
WITH cm AS (
  SELECT c.*, UPPER(LTRIM(RTRIM(c.pan_number))) AS pan_key,
         ROW_NUMBER() OVER (PARTITION BY UPPER(LTRIM(RTRIM(c.pan_number))) ORDER BY c.creation_date DESC) AS rn_pan
  FROM [test_landing wh].[m_s_market_kpi].[v_customer_master_kna1_tda] c
  WHERE c.pan_number IS NOT NULL AND LTRIM(RTRIM(c.pan_number)) <> ''
), u AS (
SELECT
  'PLAN' AS Record_Type,
  TRY_CONVERT(DATE, CONCAT(LTRIM(RTRIM(s.Financial_Year_Period)), '-01'), 23) AS Month_Date,
  CAST(s.Location AS VARCHAR(400)) AS [Location],
  CAST(s.Flat_Long AS VARCHAR(400)) AS [Flat_Long],
  CAST(s.Vertical AS VARCHAR(400)) AS [Vertical],
  CAST(s.Sub_Segment AS VARCHAR(400)) AS [Sub_Segment],
  CAST(s.product_Segment AS VARCHAR(400)) AS [Product_Segment],
  CAST(s.Sector AS VARCHAR(400)) AS [Sector],
  CAST(s.Domestic_Exports_Transfers AS VARCHAR(400)) AS [Domestic_Exports_Transfers],
  CAST(NULL AS VARCHAR(400)) AS [customer_code],
  CAST(NULL AS VARCHAR(400)) AS [customer_name],
  CAST(NULL AS VARCHAR(400)) AS [pan_number],
  CAST(NULL AS VARCHAR(400)) AS [GST_Number],
  CAST(NULL AS VARCHAR(400)) AS [customer_group],
  CAST(NULL AS VARCHAR(400)) AS [customer_category],
  CAST(NULL AS VARCHAR(400)) AS [City],
  CAST(NULL AS VARCHAR(400)) AS [train_station],
  CAST(NULL AS VARCHAR(400)) AS [region],
  CAST(NULL AS VARCHAR(400)) AS [Zone],
  CAST(NULL AS VARCHAR(400)) AS [SALESORG],
  CAST(NULL AS VARCHAR(400)) AS [sales_organisation_name],
  CAST(NULL AS VARCHAR(400)) AS [Distribution_Channel],
  CAST(NULL AS VARCHAR(400)) AS [Division],
  CAST(NULL AS VARCHAR(400)) AS [Customer_Account_Manager],
  CAST(NULL AS VARCHAR(400)) AS [Product_application_manager_name],
  CAST(NULL AS VARCHAR(400)) AS [Customer_Status],
  CAST(NULL AS VARCHAR(400)) AS [Last_Sales_Date],
  CAST(NULL AS VARCHAR(400)) AS [Invoice_Number],
  CAST(NULL AS VARCHAR(400)) AS [Material_number],
  CAST(NULL AS VARCHAR(400)) AS [Material_Description],
  CAST(NULL AS VARCHAR(400)) AS [TDCNO],
  CAST(NULL AS VARCHAR(400)) AS [Quality_Code],
  CAST(NULL AS VARCHAR(400)) AS [Dispatch_Plant],
  CAST(NULL AS VARCHAR(400)) AS [Manufacturing_Plant],
  CAST(NULL AS FLOAT) AS [Max_Thickness],
  CAST(NULL AS FLOAT) AS [Max_Width],
  CAST(NULL AS FLOAT) AS [Max_Length],
  CAST(s.Actual_Sales_Volume_in_Tonnes AS FLOAT) AS [Actual_Volume_t],
  CAST(s.Actual_Sales_Volume_in_KiloTonnes AS FLOAT) AS [Actual_Volume_KT],
  CAST(s.Actual_Net_Realization_NR_in_INR AS FLOAT) AS [Actual_NR_INR],
  CAST(s.ABP_Sales_Volume_in_Tonnes AS FLOAT) AS [ABP_Volume_t],
  CAST(s.ABP_Sales_Volume_in_KiloTonnes AS FLOAT) AS [ABP_Volume_KT],
  CAST(s.ABP_Net_Realization_NR_in_INR AS FLOAT) AS [ABP_NR_INR],
  CAST(s.Estimate_Sales_Volume_in_Tonnes AS FLOAT) AS [Estimate_Volume_t],
  CAST(s.Estimate_Sales_Volume_in_KiloTonnes AS FLOAT) AS [Estimate_Volume_KT],
  CAST(s.Estimate_Net_Realization_NR_in_INR AS FLOAT) AS [Estimate_NR_INR],
  CAST(s.OSP_Sales_Volume_in_Tonnes AS FLOAT) AS [OSP_Volume_t],
  CAST(s.OSP_Sales_Volume_in_KiloTonnes AS FLOAT) AS [OSP_Volume_KT],
  CAST(s.OSP_Net_Realization_NR_in_INR AS FLOAT) AS [OSP_NR_INR],
  CAST(s.Rowwise_Margin_INR AS FLOAT) AS [Margin_INR],
  CAST(NULL AS FLOAT) AS [Gross_Realisation_INR],
  CAST(NULL AS FLOAT) AS [Rebates_INR],
  CAST(NULL AS FLOAT) AS [Early_Payment_Discount_INR],
  CAST(NULL AS FLOAT) AS [Sales_Commission_INR],
  CAST(NULL AS FLOAT) AS [Incoming_Freight_INR],
  CAST(NULL AS FLOAT) AS [Outgoing_Freight_INR],
  CAST(NULL AS FLOAT) AS [Stk_Differential_Freight_INR],
  CAST(NULL AS FLOAT) AS [Handling_Charges_INR],
  CAST(NULL AS FLOAT) AS [Total_Freight_INR],
  CAST(NULL AS FLOAT) AS [Mfg_Cost_INR],
  CAST(NULL AS FLOAT) AS [GA_Cost_INR],
  CAST(NULL AS FLOAT) AS [GA_Cost_per_t_Location],
  CAST(NULL AS DATE) AS Last_Sales_Month,
  CAST(NULL AS DATE) AS Creation_Date,
  CAST(NULL AS INT) AS Is_Internal_Customer
FROM [test_landing wh].[m_s_market_kpi].[V_TDA_ACT01_DET_REP_Volume_NR] s
UNION ALL
SELECT
  'INVOICE' AS Record_Type,
  TRY_CONVERT(DATE, CONCAT(LTRIM(RTRIM(k.Financial_Year_Period)), '-01'), 23) AS Month_Date,
  CAST(k.Location AS VARCHAR(400)) AS [Location],
  CAST(k.Flat_Long AS VARCHAR(400)) AS [Flat_Long],
  CAST(k.Vertical AS VARCHAR(400)) AS [Vertical],
  CAST(k.Sub_Segment AS VARCHAR(400)) AS [Sub_Segment],
  CAST(k.product_Segment AS VARCHAR(400)) AS [Product_Segment],
  CAST(k.sector AS VARCHAR(400)) AS [Sector],
  CAST(k.Domestic_Exports_Transfers AS VARCHAR(400)) AS [Domestic_Exports_Transfers],
  CAST(cm.customer_code AS VARCHAR(400)) AS [customer_code],
  CAST(k.customer_name AS VARCHAR(400)) AS [customer_name],
  CAST(k.pan_number AS VARCHAR(400)) AS [pan_number],
  CAST(k.GST_TDS_REGISTRATION_NUMBER AS VARCHAR(400)) AS [GST_Number],
  CAST(k.customer_group AS VARCHAR(400)) AS [customer_group],
  CAST(k.customer_category AS VARCHAR(400)) AS [customer_category],
  CAST(k.City AS VARCHAR(400)) AS [City],
  CAST(k.train_station AS VARCHAR(400)) AS [train_station],
  CAST(k.region AS VARCHAR(400)) AS [region],
  CAST(k.Zone AS VARCHAR(400)) AS [Zone],
  CAST(k.SALESORG AS VARCHAR(400)) AS [SALESORG],
  CAST(k.sales_organisation_name AS VARCHAR(400)) AS [sales_organisation_name],
  CAST(k.Distribution_Channel AS VARCHAR(400)) AS [Distribution_Channel],
  CAST(k.Division AS VARCHAR(400)) AS [Division],
  CAST(k.Customer_Account_Manager AS VARCHAR(400)) AS [Customer_Account_Manager],
  CAST(cm.Product_application_manager_name AS VARCHAR(400)) AS [Product_application_manager_name],
  CAST(CASE WHEN UPPER(LTRIM(RTRIM(k.Is_Active))) = 'X' THEN 'Inactive (blocked)' ELSE 'Active' END AS VARCHAR(400)) AS [Customer_Status],
  CAST(cm.Last_Sales_Date AS VARCHAR(400)) AS [Last_Sales_Date],
  CAST(k.Invoice_Number AS VARCHAR(400)) AS [Invoice_Number],
  CAST(k.Material_number AS VARCHAR(400)) AS [Material_number],
  CAST(k.Material_Description AS VARCHAR(400)) AS [Material_Description],
  CAST(k.TDCNO AS VARCHAR(400)) AS [TDCNO],
  CAST(k.Quality_Code AS VARCHAR(400)) AS [Quality_Code],
  CAST(k.Dispatch_Plant AS VARCHAR(400)) AS [Dispatch_Plant],
  CAST(k.Manufacturing_Plant AS VARCHAR(400)) AS [Manufacturing_Plant],
  CAST(k.Max_Thickness AS FLOAT) AS [Max_Thickness],
  CAST(k.Max_Width AS FLOAT) AS [Max_Width],
  CAST(k.Max_Length AS FLOAT) AS [Max_Length],
  CAST(k.Volume_sales_in_tones AS FLOAT) AS [Actual_Volume_t],
  CAST(k.volume_sales_in_KT AS FLOAT) AS [Actual_Volume_KT],
  CAST(k.NR_IN_INR AS FLOAT) AS [Actual_NR_INR],
  CAST(NULL AS FLOAT) AS [ABP_Volume_t],
  CAST(NULL AS FLOAT) AS [ABP_Volume_KT],
  CAST(NULL AS FLOAT) AS [ABP_NR_INR],
  CAST(NULL AS FLOAT) AS [Estimate_Volume_t],
  CAST(NULL AS FLOAT) AS [Estimate_Volume_KT],
  CAST(NULL AS FLOAT) AS [Estimate_NR_INR],
  CAST(NULL AS FLOAT) AS [OSP_Volume_t],
  CAST(NULL AS FLOAT) AS [OSP_Volume_KT],
  CAST(NULL AS FLOAT) AS [OSP_NR_INR],
  CAST(k.Margin_INR AS FLOAT) AS [Margin_INR],
  CAST(k.Gross_Realisation AS FLOAT) AS [Gross_Realisation_INR],
  CAST(k.Rebates AS FLOAT) AS [Rebates_INR],
  CAST(k.Early_Payment_Discount AS FLOAT) AS [Early_Payment_Discount_INR],
  CAST(k.Sales_Commission AS FLOAT) AS [Sales_Commission_INR],
  CAST(k.Incoming_Freight AS FLOAT) AS [Incoming_Freight_INR],
  CAST(k.Outgoing_Freight AS FLOAT) AS [Outgoing_Freight_INR],
  CAST(k.Stk_Differential_Freight AS FLOAT) AS [Stk_Differential_Freight_INR],
  CAST(k.Handling_Charges AS FLOAT) AS [Handling_Charges_INR],
  CAST(k.Total_Freight AS FLOAT) AS [Total_Freight_INR],
  CAST(k.Act_cost_at_Mfg_Pl AS FLOAT) AS [Mfg_Cost_INR],
  CAST(k.GA_Cost_INR AS FLOAT) AS [GA_Cost_INR],
  CAST(k.DET_GA_Cost_INR_Ton AS FLOAT) AS [GA_Cost_per_t_Location],
  TRY_CONVERT(DATE, REPLACE(CONCAT('01-', cm.Last_Sales_Date), '-', ' '), 6) AS Last_Sales_Month,
  TRY_CONVERT(DATE, cm.creation_date, 112) AS Creation_Date,
  CASE WHEN LOWER(k.customer_name) LIKE '%tata steel downstream products limi%' OR LOWER(k.customer_name) LIKE '%jamshedpur continuous annealing%' OR LOWER(k.customer_name) LIKE '%tata international west asia dmcc%' OR LOWER(k.customer_name) LIKE '%tata international singapore pte lt%' OR LOWER(k.customer_name) LIKE '%tata bluescope steel private limite%' THEN 1 ELSE 0 END AS Is_Internal_Customer
FROM [test_landing wh].[m_s_market_kpi].[v_ke30_mapped_demandpool_tda] k
LEFT JOIN cm ON cm.pan_key = UPPER(LTRIM(RTRIM(k.pan_number))) AND cm.rn_pan = 1
UNION ALL
SELECT
  'CUSTOMER' AS Record_Type,
  CAST(NULL AS DATE) AS Month_Date,
  CAST(NULL AS VARCHAR(400)) AS [Location],
  CAST(NULL AS VARCHAR(400)) AS [Flat_Long],
  CAST(NULL AS VARCHAR(400)) AS [Vertical],
  CAST(NULL AS VARCHAR(400)) AS [Sub_Segment],
  CAST(NULL AS VARCHAR(400)) AS [Product_Segment],
  CAST(NULL AS VARCHAR(400)) AS [Sector],
  CAST(NULL AS VARCHAR(400)) AS [Domestic_Exports_Transfers],
  CAST(c.customer_code AS VARCHAR(400)) AS [customer_code],
  CAST(c.customer_name AS VARCHAR(400)) AS [customer_name],
  CAST(c.pan_number AS VARCHAR(400)) AS [pan_number],
  CAST(c.GST_TDS_REGISTRATION_NUMBER AS VARCHAR(400)) AS [GST_Number],
  CAST(NULL AS VARCHAR(400)) AS [customer_group],
  CAST(c.customer_category AS VARCHAR(400)) AS [customer_category],
  CAST(c.City AS VARCHAR(400)) AS [City],
  CAST(c.train_station AS VARCHAR(400)) AS [train_station],
  CAST(c.region AS VARCHAR(400)) AS [region],
  CAST(c.Zone AS VARCHAR(400)) AS [Zone],
  CAST(c.SALESORG AS VARCHAR(400)) AS [SALESORG],
  CAST(c.sales_organisation_name AS VARCHAR(400)) AS [sales_organisation_name],
  CAST(c.Distribution_Channel AS VARCHAR(400)) AS [Distribution_Channel],
  CAST(c.Division AS VARCHAR(400)) AS [Division],
  CAST(c.Customer_Account_Manager AS VARCHAR(400)) AS [Customer_Account_Manager],
  CAST(c.Product_application_manager_name AS VARCHAR(400)) AS [Product_application_manager_name],
  CAST(CASE WHEN UPPER(LTRIM(RTRIM(c.is_block))) = 'X' THEN 'Inactive (blocked)' ELSE 'Active' END AS VARCHAR(400)) AS [Customer_Status],
  CAST(c.Last_Sales_Date AS VARCHAR(400)) AS [Last_Sales_Date],
  CAST(NULL AS VARCHAR(400)) AS [Invoice_Number],
  CAST(NULL AS VARCHAR(400)) AS [Material_number],
  CAST(NULL AS VARCHAR(400)) AS [Material_Description],
  CAST(NULL AS VARCHAR(400)) AS [TDCNO],
  CAST(NULL AS VARCHAR(400)) AS [Quality_Code],
  CAST(NULL AS VARCHAR(400)) AS [Dispatch_Plant],
  CAST(NULL AS VARCHAR(400)) AS [Manufacturing_Plant],
  CAST(NULL AS FLOAT) AS [Max_Thickness],
  CAST(NULL AS FLOAT) AS [Max_Width],
  CAST(NULL AS FLOAT) AS [Max_Length],
  CAST(NULL AS FLOAT) AS [Actual_Volume_t],
  CAST(NULL AS FLOAT) AS [Actual_Volume_KT],
  CAST(NULL AS FLOAT) AS [Actual_NR_INR],
  CAST(NULL AS FLOAT) AS [ABP_Volume_t],
  CAST(NULL AS FLOAT) AS [ABP_Volume_KT],
  CAST(NULL AS FLOAT) AS [ABP_NR_INR],
  CAST(NULL AS FLOAT) AS [Estimate_Volume_t],
  CAST(NULL AS FLOAT) AS [Estimate_Volume_KT],
  CAST(NULL AS FLOAT) AS [Estimate_NR_INR],
  CAST(NULL AS FLOAT) AS [OSP_Volume_t],
  CAST(NULL AS FLOAT) AS [OSP_Volume_KT],
  CAST(NULL AS FLOAT) AS [OSP_NR_INR],
  CAST(NULL AS FLOAT) AS [Margin_INR],
  CAST(NULL AS FLOAT) AS [Gross_Realisation_INR],
  CAST(NULL AS FLOAT) AS [Rebates_INR],
  CAST(NULL AS FLOAT) AS [Early_Payment_Discount_INR],
  CAST(NULL AS FLOAT) AS [Sales_Commission_INR],
  CAST(NULL AS FLOAT) AS [Incoming_Freight_INR],
  CAST(NULL AS FLOAT) AS [Outgoing_Freight_INR],
  CAST(NULL AS FLOAT) AS [Stk_Differential_Freight_INR],
  CAST(NULL AS FLOAT) AS [Handling_Charges_INR],
  CAST(NULL AS FLOAT) AS [Total_Freight_INR],
  CAST(NULL AS FLOAT) AS [Mfg_Cost_INR],
  CAST(NULL AS FLOAT) AS [GA_Cost_INR],
  CAST(NULL AS FLOAT) AS [GA_Cost_per_t_Location],
  TRY_CONVERT(DATE, REPLACE(CONCAT('01-', c.Last_Sales_Date), '-', ' '), 6) AS Last_Sales_Month,
  TRY_CONVERT(DATE, c.creation_date, 112) AS Creation_Date,
  CASE WHEN LOWER(c.customer_name) LIKE '%tata steel downstream products limi%' OR LOWER(c.customer_name) LIKE '%jamshedpur continuous annealing%' OR LOWER(c.customer_name) LIKE '%tata international west asia dmcc%' OR LOWER(c.customer_name) LIKE '%tata international singapore pte lt%' OR LOWER(c.customer_name) LIKE '%tata bluescope steel private limite%' THEN 1 ELSE 0 END AS Is_Internal_Customer
FROM [test_landing wh].[m_s_market_kpi].[v_customer_master_kna1_tda] c
)
SELECT
  u.*,
  UPPER(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(LTRIM(RTRIM(u.Product_Segment)), ' ', ''), '-', ''), '(', ''), ')', ''), '_', '')) AS Product_Segment_Search,
  UPPER(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(LTRIM(RTRIM(u.Sub_Segment)), ' ', ''), '-', ''), '(', ''), ')', ''), '_', '')) AS Sub_Segment_Search,
  UPPER(LTRIM(RTRIM(u.customer_name))) AS Customer_Name_Search,
  CASE WHEN u.Month_Date = MAX(CASE WHEN u.Record_Type IN ('PLAN', 'INVOICE') AND ISNULL(u.Actual_Volume_t, 0) <> 0 AND u.Month_Date <= DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1) THEN u.Month_Date END)
                            OVER (PARTITION BY u.Record_Type) THEN 1 ELSE 0 END AS Is_Latest_Actual_Month,
  CONVERT(VARCHAR(7), u.Month_Date, 126) AS Financial_Year_Period,
  CONCAT(LEFT(DATENAME(MONTH, u.Month_Date), 3), '-', RIGHT(CAST(YEAR(u.Month_Date) AS VARCHAR(4)), 2)) AS Month_Label,
  CONCAT('FY', RIGHT(CAST(CASE WHEN MONTH(u.Month_Date) >= 4 THEN YEAR(u.Month_Date) + 1 ELSE YEAR(u.Month_Date) END AS VARCHAR(4)), 2)) AS FY,
  CONCAT('Q', (((MONTH(u.Month_Date) + 8) % 12) + 3) / 3) AS FY_Quarter,
  CASE WHEN ((MONTH(u.Month_Date) + 8) % 12) + 1 <= 6 THEN 'H1' ELSE 'H2' END AS FY_Half,
  DATEDIFF(MONTH, u.Month_Date, DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)) AS Months_Ago,
  CASE WHEN u.Month_Date = DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1) THEN 1 ELSE 0 END AS Is_Current_Month,
  CASE WHEN u.Month_Date = DATEADD(MONTH, -1, DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)) THEN 1 ELSE 0 END AS Is_Last_Month,
  CASE WHEN CASE WHEN MONTH(u.Month_Date) >= 4 THEN YEAR(u.Month_Date) + 1 ELSE YEAR(u.Month_Date) END = CASE WHEN MONTH(DATEADD(MONTH, -1, DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1))) >= 4 THEN YEAR(DATEADD(MONTH, -1, DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1))) + 1 ELSE YEAR(DATEADD(MONTH, -1, DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1))) END AND u.Month_Date < DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1) THEN 1 ELSE 0 END AS Is_YTD,
  CASE WHEN CASE WHEN MONTH(u.Month_Date) >= 4 THEN YEAR(u.Month_Date) + 1 ELSE YEAR(u.Month_Date) END = CASE WHEN MONTH(DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)) >= 4 THEN YEAR(DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)) + 1 ELSE YEAR(DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)) END THEN 1 ELSE 0 END AS Is_Current_FY,
  CASE WHEN u.Month_Date >= DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1) AND u.Month_Date <= DATEFROMPARTS(CASE WHEN MONTH(DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)) >= 4 THEN YEAR(DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)) + 1 ELSE YEAR(DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)) END, 3, 1) THEN 1 ELSE 0 END AS Is_Estimate_Window,
  CASE WHEN u.Month_Date IS NULL THEN NULL
       WHEN u.Month_Date = DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1) THEN 'Provisional - current month actuals entered before 6am today'
       WHEN u.Month_Date = DATEADD(MONTH, -1, DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)) AND DAY(GETDATE()) <= 7 THEN 'Validating - last month final after the post-cost run (after the 7th)'
       WHEN u.Month_Date > DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1) THEN 'Future - plan / estimate only' ELSE 'Final' END AS Data_Status,
  CASE WHEN u.Flat_Long LIKE '%Flat%' THEN 'Flat' WHEN u.Flat_Long LIKE '%Long%' THEN 'Long' END AS Product_Category,
  CASE WHEN u.Domestic_Exports_Transfers LIKE '%Transfer%' THEN 0 WHEN u.Domestic_Exports_Transfers IS NULL THEN NULL ELSE 1 END AS Is_DE,
  u.Total_Freight_INR AS Freight_For_Totals_INR,
  ISNULL(u.Mfg_Cost_INR, 0) + ISNULL(u.GA_Cost_INR, 0) AS Total_Dispatch_Cost_INR
FROM u;
GO
