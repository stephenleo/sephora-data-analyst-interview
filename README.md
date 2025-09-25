# Sephora Data Analyst Interview Case Study

We want to boost our E-Commerce app purchase conversion rate. Analyse the clickstream data to identify the key areas of improvement.

## Data Description
The dataset contains synthetic clickstream data simulating our E-Commerce operations. Each row represents a user action on the E-Commerce store, with the following columns:

- `timestamp`: The date and time of the action
- `session_id`: Unique identifier for the user session
- `channel`: App or Web
- `device`: Information about the device used (e.g., iOS, Android, Desktop)
- `customer_id`: Unique identifier for the customer
- `customer_join_date`: The date the customer joined Sephora loyalty program
- `page_view`: The page viewed by the user. hp for homepage, pdp for product detail page, cart for shopping cart, and checkout for payment page.
- `event_name`: The name of the event (e.g., click, view, purchase)

In the real world, the posterior probability of a feature_1_click event depends the prior probability of a feature_1_view event (You cannot click on something before you view it). However, for simplicity, in this synthetic dataset, you can treat all events as independent.

## Possible User Journey
```mermaid
graph LR
A((Start)) --> HP{Home Page};
A --> PDP{Product Detail Page};
HP --> PDP;
PDP --> HP;
PDP --> PDP;
HP --> C{Cart Page};
PDP --> C;
C --> G{Checkout Page};
G --> P((Purchase Complete));
```

## Objective
Analyze the clickstream data to identify key areas of improvement that can help boost the purchase conversion rate. Some suggestions are:
- Calculate the conversion rate for each stage and overall conversion rate to find drop-off points. Eg: `HP to PDP conversion rate = (Number of sessions with PDP views / Number of sessions with HP views) * 100`
- Which features have best and worst drop-off rates?
- Analyze the impact of different channels, devices, customer segments, etc
- Identify potential areas for A/B testing to improve conversion rates.

## Technical Requirements
- Use SQL or Python for data analysis.
- Use any Python visualisation library or any other data visualisation tool (e.g., PowerBI, Excel, Gsheet).

## Deliverables
1. Code used for analysis (SQL queries or Python scripts).
2. A slide deck summarizing your findings and recommendations with all hypothesis and assumptions clearly stated.

Good luck!