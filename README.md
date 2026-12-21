# Luis Bernabel Lozano

I’m a senior data engineer who likes finding out why the numbers are wrong. I started as an Oracle DBA in 2013, wrote Java for online stores, and now build sales and inventory pipelines on AWS.

<img src="assets/stock-age.svg" width="100%" alt="Three units stay on the shelf, but a late receipt shows that one of them is older than first reported.">

That animation is a five-row example from my [Inventory Age Audit](https://github.com/Trigger00/inventory-age-audit). Stock counts can balance while stock age is wrong.

## From work

**The case of the missing day.** Inventory records were shifting by one day. I traced it to a date-to-text conversion in Apache NiFi and fixed it by keeping the original type in Parquet.

**Restarts without starting over.** At Cencosud Chile, I added S3 checkpoints so price and stock extraction can resume after a Kubernetes pod restarts. I also got the core online availability calculation down to about 3 hours.

**Forecasting at Belcorp.** I added 12 moving-average features to demand models and moved orchestration from Django on EC2 to Airflow, saving an estimated US$800–900 a month per retired instance.

## Try breaking these

- [**Inventory Age Audit**](https://github.com/Trigger00/inventory-age-audit): recalculating only the 25 products with late receipts, out of 500, matched a full rebuild of 100,000 simulated movements.
- [**Retail Forecast Review**](https://github.com/Trigger00/retail-forecast-review): the more accurate forecast cost more. Simulated loss rose 6.8% when shortages cost twice as much as excess stock.
- [**Retail Assistant Evaluation**](https://github.com/Trigger00/retail-assistant-eval): sending 28 of 80 Spanish and English queries to review cut routing errors from 22 to 2.
- [**Bike Demand Pipeline**](https://github.com/Trigger00/bike-demand-pipeline): should a model ship if it improves overall but gets one station worse?

These are personal projects with public or synthetic data and automated tests, built with AI assistance.

## Say hello

I’m open to international roles in data engineering, ML platforms and data architecture. Find me on [LinkedIn](https://www.linkedin.com/in/luis-b-aba38357/).

Python, SQL, PySpark, Airflow, AWS Glue, Redshift, Snowflake. AWS Certified Solutions Architect and DevOps Engineer, both Professional.
