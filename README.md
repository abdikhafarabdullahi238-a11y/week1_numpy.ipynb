The problem Many boda boda riders in Garissa / Kenya cannot get a motorbike loan because banks have no way to know if they will repay.This affects riders, their families, and lenders who lose money to defaulters.
The prediction AI will predict: Will this rider repay the loan or default?Output: Repay / Default
The Data needed: Age, daily M-Pesa income, years riding, past loan history, locationWhere from: M-Pesa records, SACCO / lender records, rider application form
The paradigm Supervised (Classification)Why? Because we have past data with labels - past riders are already marked "repaid" or "defaulted". We want to predict a category for a new rider, not a number. 
The risks Could be unfair if it learns to reject riders from one area or tribe just because past data was biased. Need to check for fairness.
