# Tata Data Visualisation Job Simulation

A virtual job simulation by Tata on Forage, completed in May 2025 ([certificate](MyXvBcppsW2FkNYCX_ifobHAoMjQs9s6bKS_TyGnsefEQtgbN4aaW_1747997660195_completion_certificate.pdf)). It is a self-paced course with a fictional client, not employment.

## The task

An online shop's CEO and CMO want to understand revenue, customers and demand before deciding where to expand.

## What is here

| File | What it contains |
|---|---|
| [TASK 1](TASK%201) | Eight questions for the CEO and CMO |
| [TASK 2](TASK%202) | Which chart suits each business question, and why |
| [Task 3.pbix](Task%203.pbix) | Power BI report with four pages |
| [Task 4 (1).mp4](Task%204%20%281%29.mp4) | Example presentation video. **I did not make this video** |

### The Power BI report

| Page | Question | Chart |
|---|---|---|
| 1 | How does revenue change over the year? | Area chart by month |
| 2 | Which countries bring in the most? | Columns of revenue and quantity by country |
| 3 | Who are the biggest customers? | Columns of revenue by customer |
| 4 | Where is demand highest? | Map of quantity by country |

## Tools

| Tool | What it was used for |
|---|---|
| Power BI Desktop | The report |
| Power Query | Removing bad rows |
| DAX | Revenue column: `Quantity * UnitPrice` |

## Problems and solutions

| Problem | Solution |
|---|---|
| Quantities below 1, which would count as negative sales | Filtered out |
| Unit prices below 0 | Filtered out |
| The data has no revenue column | Added a calculated column |

## About this page

This is a 2025 learning project. The README was redrafted in December 2026 with an AI assistant (Claude), which checked it against the files in this repository.
