 # BigQuery and Data Warehouse Notes

## Partitioning and Clustering

Both features help BigQuery read less data for analytical queries, but they organize data at different levels.

| Feature | What it does | A good fit |
| --- | --- | --- |
| Partitioning | Splits a table into partitions using a `DATE`, `TIMESTAMP`, or integer-range column, or the ingestion time. A query can skip partitions when it filters on the partitioning column. | Large tables commonly filtered by date or another range. |
| Clustering | Organizes rows by the values of one or more clustering columns within the table or its partitions. BigQuery can skip storage blocks that cannot match a filter. | Queries that repeatedly filter or aggregate by useful columns, often including higher-cardinality columns. |

Partitioning creates table partitions; clustering does not create another table or partition. They can be used together. For clustering, column order matters: put the column used most often for filtering first.

## BigQuery in Brief

- BigQuery is a managed, columnar analytics platform designed for OLAP workloads.
- Storage and query compute are separated, so data can remain stored while compute is used to run queries.
- SQL is used to query and manage data.
- Datasets and tables can form a central warehouse or subject-specific data marts. Partitioning and clustering are physical organization choices that can make queries more efficient; they do not define whether a table is a warehouse or a mart.

## OLTP and OLAP

| | OLTP | OLAP |
| --- | --- | --- |
| Meaning | Online Transaction Processing | Online Analytical Processing |
| Main job | Run an operational application and record current transactions. | Analyze data across time, departments, or business processes. |
| Typical workload | Many small inserts, updates, and lookups. | Fewer, larger scans, joins, and aggregations. |
| Typical data design | Often normalized to reduce duplication and support updates. | Often modeled for reading and analysis, for example with facts and dimensions. |
| In the diagram | Operational systems on the left are common OLTP sources. | The warehouse and its marts are the OLAP side. |

The staging area is an intermediate part of the data pipeline, not usually the operational system or the final analytics layer.

## Reading the Architecture Diagram

![Data warehouse architecture: operational systems and files flow through staging and a warehouse into subject-area marts for users.](image-1.png)

| Diagram component | What it represents |
| --- | --- |
| Data sources | Operational systems provide transactional records; flat files provide batch data. These are inputs to the analytics pipeline. |
| Staging area | A landing and processing area for extracted data. Pipelines can validate, standardize, or deduplicate it before loading it onward. It is not normally the final place for business reporting. |
| Warehouse | A central, integrated store of data from multiple sources, often including detailed raw data, summaries, and metadata. This is the broad enterprise-wide OLAP layer. |
| Data marts | Smaller, subject-oriented views or datasets, such as purchasing, sales, and inventory. They are derived from or aligned with the warehouse and make relevant data easier for a team or use case to analyze. A mart can be a separate table, dataset, or view; it does not have to be a separate database server. |
| Users | Analysis, reporting, and data-mining tools or people query the data marts. The crossed arrows show that a user or tool may use more than one mart. |

### End-to-End Flow

1. Extract data from operational systems and files.
2. Land it in staging, then validate and prepare it.
3. Integrate it into the central warehouse, retaining shared definitions and history.
4. Publish subject-specific data marts for purchasing, sales, inventory, or other needs.
5. Analysts and reporting tools query the warehouse or marts for OLAP; operational applications continue to use their OLTP systems.

In a BigQuery implementation, BigQuery can host both the warehouse tables and mart tables or views. The diagram describes logical roles, not necessarily separate products or servers.




