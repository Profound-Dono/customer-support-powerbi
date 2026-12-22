# Customer Support Operations & Service Quality Analysis
This project analyzes a synthetic customer support ticket dataset using Microsoft Power BI.

The goal was to investigate support workload, response-time performance, SLA compliance, ticket resolution, reopened tickets, and customer satisfaction.

The dashboards are designed to answer practical operational questions that a support or customer-experience team could use to monitor service quality and identify areas for further investigation.

*Executive Dashboard:*
<img width="1141" height="635" alt="01_executive_dashboard" src="https://github.com/user-attachments/assets/7ddeb877-41bb-47bc-b0a0-934bfb40a9c4" />

*Operations Dashboard:*
<img width="1141" height="635" alt="02_operations_dashboard" src="https://github.com/user-attachments/assets/676b95e0-7dab-44ce-b3f1-431b59727b18" />

*Customer Experience Dashboard:*
<img width="1141" height="635" alt="03_customer_experience_dashboard" src="https://github.com/user-attachments/assets/e6e5267f-392e-4fc4-9fce-2e8261fea0b2" />

## Key Findings

- Response performance varies across support operations

SLA breach rates and median response times vary across priorities and queues, providing areas for further operational investigation.

- A measurable unresolved workload remains

225 of the 4,000 tickets in the dataset were unresolved at the time of analysis, representing approximately 5.6% of all tickets.

- CSAT coverage is limited

CSAT was available for 1,226 of the 4,000 tickets, representing approximately 30.7% of the dataset.

Therefore, CSAT results should be interpreted as survey-based results rather than as a complete representation of all tickets.

## Recommendations
1. Investigate SLA performance by priority and queue to identify areas requiring operational review.

2. Review queues with the largest unresolved backlogs and investigate whether workload, ticket complexity, or resolution processes contribute to the backlog.

3. Increase CSAT survey coverage to provide a larger sample for customer-experience analysis.


## How I did it
I cleaned the raw support dataset using Power Query, prepared and modelled the data in Power BI using DAX. Created business metrics for this analysis and three dashboards in Power BI. During this process I identified operational patterns, noted limitations and translated my analysis into practical recommendations.

## Limitations
- The dataset is synthetic rather than production customer-support data.

- The SLA targets used in this project are analytical assumptions.

- CSAT is missing for a substantial proportion of tickets, so customer-experience results should be interpreted with this limitation in mind.

- The analysis identifies relationships and operational patterns but does not establish causal relationships.

## Explore it
https://github.com/Profound-Dono/customer-support-powerbi/blob/07e504732ee7483a6e629388c80078250ad65cac/Customer_Support_Dashboard.pbix
