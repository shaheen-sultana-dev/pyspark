# Big Data Processing Pipeline: E-Commerce Analysis with PySpark

## 📌 Project Overview
This project architects a distributed data processing pipeline using Apache Spark (PySpark) to ingest, clean, and analyze a 500,000-row e-commerce dataset. The pipeline demonstrates core big data optimization strategies, including early filtering, multi-table joins, advanced aggregations, and strategic data partitioning to derive business metrics efficiently.

## 🛠️ Tech Stack
* **Framework:** Apache Spark (PySpark)
* **Language:** Python 3
* **Environment:** Jupyter Notebook / Local Spark Cluster
* **Concepts:** Distributed Computing, Lazy Evaluation, Window Functions

## 🔍 Pipeline Architecture (Project Phases)

* **Phase 1: Data Ingestion & Strategic Filtering** 
  Demonstrated the big data principle of "pushing filters early." Removed invalid transactions immediately upon ingestion to drastically reduce the volume of data shuffled across the cluster during downstream transformations. Added calculated columns using Spark SQL expressions.
* **Phase 2: Multi-Table Joins & Aggregations** 
  Created a dimensional lookup dataframe for global regions and performed a Left Join to map these regions to the massive transaction dataset. Aggregated the distributed data to calculate total monthly regional revenue.
* **Phase 3: Advanced Analysis using Window Functions** 
  Utilized PySpark `Window` functions to partition the dataset by Country and rank customers by their total lifetime spend, successfully isolating the #1 top-spending VIP in every global market without using expensive global sorting operations.
* **Phase 4: Strategic Data Partitioning & Export** 
  Wrote the fully transformed dataset back to disk, strictly partitioned by `Country`. This optimizes the data lake for future queries, allowing downstream Spark jobs to leverage partition pruning and scan only relevant directories.

## 💡 Key Big Data Concepts Highlighted
* **Partition Pruning Preparation:** Exporting the final dataset partitioned by country ensures that future read operations are exponentially faster.
* **Resource Optimization:** Filtering out missing Customer IDs and negative quantities in Phase 1 prevented the processing of unnecessary "dead" data.
* **Distributed Ranking:** Leveraging `Window.partitionBy()` proved the ability to perform complex, group-specific ranking across distributed data partitions.

## 🚀 How to Run the Code
1. Ensure you have Python and Apache Spark installed on your machine (with `HADOOP_HOME` configured if running on Windows).
2. Clone this repository.
3. Place the e-commerce `data.csv` file in the root directory.
4. Run the Jupyter Notebook sequentially to execute the Spark jobs. The final partitioned dataset will be generated in an `/output` directory.
