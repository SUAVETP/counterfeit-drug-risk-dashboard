&#x20;**Metrics Definition**



This section defines the key metrics used in the dashboard.



\---



\## Total Verifications



Counts all verification attempts.



\*\*Formula:\*\*

COUNT(VerificationLog\[VerificationID])



\---



\## Total Invalid Attempts



Counts all invalid verification attempts.



\*\*Formula:\*\*

SUM(VerificationLog\[InvalidFlag])



\---



\## Total Duplicate Attempts



Counts all duplicate verification attempts.



\*\*Formula:\*\*

SUM(VerificationLog\[DuplicateFlag])



\---



\## Total Fraud (Suspicious Verifications)



Represents all suspicious verification activity, defined as invalid or duplicate attempts.



\*\*Formula:\*\*

SUM(VerificationLog\[FraudFlag])



\---



\## Fraud Rate



Measures the proportion of verification attempts that are suspicious.



\*\*Formula:\*\*

Total Fraud / Total Verifications



\*\*Format:\*\* Percentage



\---



\## High Risk Batches



Counts the number of batches with at least one fraudulent verification attempt.



\*\*Formula:\*\*

CALCULATE(

&#x20;   DISTINCTCOUNT(VerificationLog\[BatchID]),

&#x20;   VerificationLog\[FraudFlag] = 1

)



\---



\## Month-over-Month (MoM) Change



Measures how a metric changes compared to the previous month.



\*\*Example (Fraud Rate MoM):\*\*



(Current Month - Previous Month) / Previous Month



Used to track trends and detect increases or decreases in activity over time.

