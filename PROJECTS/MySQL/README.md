# Logistics Optimization for Delivery Routes — SQL

## Project overview

This project uses SQL to explore delivery and logistics operations. The queries focus on shipment records, route delays, warehouse performance, delivery-agent performance, and operational KPIs.

## Analysis covered

- Identify duplicate records and inspect data-quality issues
- Handle missing traffic-delay values
- Calculate delivery duration using date differences
- Rank routes and compare route-level performance
- Use common table expressions (CTEs) to organise multi-step analysis
- Review warehouse and delivery-agent performance
- Track shipments and summarise operational metrics

## SQL concepts demonstrated

- SELECT, WHERE, ORDER BY
- GROUP BY and aggregate functions
- CASE expressions
- Date calculations
- Common table expressions (CTEs)
- Ranking and window-function patterns

## Files

- `Amazon sql project.sql` — SQL queries and analysis
- `Logistics Optimization for Delivery Routes – Amazon.pptx` — supporting presentation file (please verify the file opens correctly before sharing)

## Notes

Review the update logic for missing traffic-delay values before relying on route-level averages: the intended calculation should be grouped by route if the business rule is to fill each route using its own average.

This repository contains a learning project. Validate the SQL against the source dataset and database schema before using it in a production workflow.
