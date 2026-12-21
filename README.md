# Healthcare-Payment-Audit-PowerBI
End-to-end Star Schema data model and Power BI audit dashboard evaluating hospital payer reimbursement accuracy and underpayment recovery.
Executive Summary: An end-to-end Star Schema data model and interactive Power BI report designed to audit hospital reimbursement accuracy against contracted payer fee schedules, isolate underpayment veriances, and prioritize billing recovery opportunities.
Key Audit Findings & Features
Underpayment Recovery Identified: Isolated $108,020.11 in net underpayment variances across $1.98M in expected contracted payments ('$1.87M' actual received) across 500 simulated hospital claims.
Relational Modeling & DAX: Built a Star Schema ('Fact_Claims', 'Dim_Payer', 'Dim_Facility') with custom DAX measures tracking Total Expected Payment, Total Actual Paid, Net Payment Variance, and Underpayment Recovery.
Actionable Exception Log: Configured a filtered claim-level audit log isolating underpaid claims ('Variance < -10') by insurance payer and hospital facility for revenue-cycle follow-up.
