# Air Quality in Serbia: Automated Analytics and Visualization

End-to-end data project in Microsoft Fabric: daily ingestion of open air-quality data (SEPA), Bronze/Silver/Gold processing with PySpark, a star-schema semantic model and Power BI dashboard.


## Data source
Serbian Environmental Protection Agency (SEPA) open data: https://opendata.kosava.cloud

## Architecture

- **Bronze:** raw daily files from the API
- **Silver:** cleaned measurements joined with stations (PySpark, Delta)
- **Gold:** aggregated tables for reporting
- **Model and report:** star schema, DAX measures, Power BI (Direct Lake)

A scheduled Data pipeline runs the ingestion and both notebooks once a day.

## Tech stack
Microsoft Fabric, PySpark, Delta tables, Power BI, DAX.





