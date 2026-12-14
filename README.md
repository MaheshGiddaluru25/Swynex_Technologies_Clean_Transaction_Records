# Swynex_Technologies_Clean_Transaction_Records

## Purpose

Clean the raw retail transaction file, quarantine unusable rows, calculate revenue, and document every step so a reviewer can reproduce the work.

## Tools
Python 3, pandas, Jupyter Notebook
Excel (used only to cross-check the results)

## Files

# Role	                                                  # File
Original input (never modified)	                          Raw_Data.csv (525 rows)
Working notebook	                                        (your notebook name, e.g. data_cleaning.ipynb)
Clean data	                                              Retail_sales_cleaned.csv (483 rows, with a Revenue column)
Non-returned records	                                    Retail_sales_non_returned.csv (444 rows)
Returned records	                                        Retail_sales_returned.csv (39 rows)
Duplicates removed	                                      Retail_sales_duplicates_removed.csv (25 rows)
Quarantined rows	                                        Retail_sales_quarantined.csv (17 rows, with a reason column)
Quality log	                                              data-quality-log.csv (issues DQ01-DQ07)
Validation tests	                                        validation-template.csv

# Data description

Column	                                                  Meaning
order_id	                                                Order identifier (text, e.g. ORD-0073)
date	                                                    Order date, expected as YYYY-MM-DD
region	                                                  North, South, East or West
category	                                                Electronics, Home, Office or Accessories
quantity	                                                Units sold
unit_price	                                              Price per unit
unit_cost	                                                Cost per unit (carried through, not used in revenue)
returned	                                                1 = returned, 0 = not returned

# Steps

1. Load the raw file into raw_df (order_id read as text). raw_df is never changed.
2. Remove exact duplicates: rows identical in all 8 columns, keeping the first copy. 525 -> 500. Distinct transactions are kept even if quantity or price match, because their order IDs differ.
3. Trim category labels (e.g. home  -> Home).
4. Parse dates strictly with format %Y-%m-%d. Anything else becomes invalid.
5. Quarantine rows with an invalid date or a missing unit_price. They are not fixed or filled in. The quarantine file keeps the original text of the bad values.
6. Calculate revenue = quantity x unit_price for valid records, and split into non-returned (returned = 0) and returned (returned = 1).
7. Reconcile every raw row: duplicates + quarantined + accepted = raw.

# Data quality issues found
ID	      Issue	                                                              Rows	   Action
DQ01	    Exact duplicate rows	                                              25	     Removed, first copy kept
DQ02	    Missing dates	                                                      0	       n/a
DQ03	    Invalid dates (invalid-date)	                                      10	     Quarantined
DQ04	    Missing unit prices	                                                8	       Quarantined
DQ05	    Repeated order IDs after deduplication	                            0	       Inspected, none found
DQ06	    Rows with both date and price problems	                            1	       Counted once
DQ07	    Total unique quarantined rows	                                      17	     Quarantined (10 + 8 - 1)
-	 Category labels with extra spaces or wrong case	                          9	       Trimmed and standardised

# Results
Item	                                                                          Count
Raw rows	                                                                      525
Exact duplicates removed	                                                      25
Rows after duplicate removal	                                                  500
Invalid dates	                                                                  10
Missing unit prices	                                                            8
Rows with both problems	                                                        1
Unique quarantined rows	                                                        17
Accepted (clean) rows	                                                          483
Non-returned rows / revenue	                                                    444 / 699,180
Returned rows / revenue (excluded)	                                            39 / 55,790
Reconciliation	                                                                25 + 17 + 483 = 525

# Validation tests
Test	         Expected	                                                                                     Observed	      Result
T01            Normal input	525 = 25 + 17 + 483; revenue 699,180	                                             same	          PASS
T02            Missing or empty input	0 rows, no crash	                                                     same	          PASS
T03            Constraint violation (required columns missing)	Stops with an error, no clean file written	 same	          PASS

# Assumptions
1. Only dates written exactly as YYYY-MM-DD are valid.
2. A duplicate means all 8 columns are identical.
3. Returned records are valid sales, so they stay in the clean data but are left out of the headline revenue.
4. Revenue uses unit_price only (no discounts or tax).

# Limitations
1. Missing prices are not estimated, so the 17 quarantined rows need correction at the source before they can be used.
2. Near-duplicates (same order_id with small differences) are flagged, not removed. None were found.
3. Category cleaning is only trimming and capitalisation; misspellings are not corrected.

# Conclusion
The raw file had 525 records. Removing exact duplicates (25) left 500 unique transactions. Of these, 17 were quarantined because of an invalid date (10) or a missing unit price (8); one record had both problems. The remaining 483 records are valid. Of these, 444 are non-returned sales with revenue of 699,180, and 39 are returned sales (55,790), which are excluded from the total. Every raw record is accounted for: 25 + 17 + 483 = 525. The 17 quarantined records need correct dates or prices from the source before they can be included.

