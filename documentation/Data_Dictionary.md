&#x20;**Data Dictionary**



This project uses four main tables: Products, Batches, Verification Logs, and DateTable.



\---



\## 1. Products Table



| Column      | Description |

|------------|-------------|

| ProductID   | Unique identifier for each product |

| ProductName | Name of the pharmaceutical product |

| Category    | Product category (e.g., Antimalarial, Antibiotic) |



\*\*Purpose:\*\*

Defines all products and enables analysis by category.



\---



\## 2. Batches Table



| Column           | Description |

|------------------|-------------|

| BatchID          | Unique identifier for each batch |

| ProductID        | Links batch to a product |

| Distributor      | Distributor responsible for the batch |

| ProductionDate   | Date the batch was manufactured |

| ExpiryDate       | Expiry date of the batch |

| ProductionVolume | Number of units produced |



\*\*Purpose:\*\*

Provides context for analyzing fraud at the batch level.



\---



\## 3. VerificationLog Table



| Column             | Description |

|--------------------|-------------|

| VerificationID     | Unique identifier for each verification |

| CodeID             | Product code entered by the user |

| BatchID            | Links to the batch |

| VerificationDate   | Date of verification |

| State              | Nigerian state where verification occurred |

| VerificationStatus | Result: Valid, Invalid, or Duplicate |



\### Derived Columns:



| Column        | Description |

|--------------|-------------|

| InvalidFlag   | 1 if Invalid, else 0 |

| DuplicateFlag | 1 if Duplicate, else 0 |

| FraudFlag     | 1 if Invalid or Duplicate, else 0 |



\*\*Purpose:\*\*

This is the main fact table used for all analysis.



\---



\## 4. DateTable



| Column      | Description |

|------------|-------------|

| Date        | Calendar date |

| Year        | Year |

| Month       | Month name |

| MonthNumber | Month number |

| YearMonth   | Year-Month format |



\*\*Purpose:\*\*

Supports time-based analysis and trend calculations.



\---



\## Relationships



Products → Batches → VerificationLog



\- Products\[ProductID] → Batches\[ProductID]

\- Batches\[BatchID] → VerificationLog\[BatchID]

\- DateTable\[Date] → VerificationLog\[VerificationDate]



\---



\## Notes



\- Fraud is defined as Invalid or Duplicate verification attempts.

\- Data is simulated but designed to reflect real-world verification behavior.

\- Certain states and patterns may exhibit higher fraud rates to simulate risk scenarios.

