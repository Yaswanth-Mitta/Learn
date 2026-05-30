# AWS Analytics Services: Athena vs Glue

## Table of Contents
1. [Athena (SQL Query Service)](#athena)
2. [Glue (ETL and Data Catalog)](#glue)
3. [How They Work Together](#how-together)
4. [Comparison Table](#comparison)
5. [When to Use What](#when-to-use)
6. [Real-World Scenarios](#real-world-scenarios)

---

## Athena (SQL Query Service)

### What is Athena?
- **Serverless SQL query engine** for S3 data
- Write **SQL queries** directly against files in S3
- **No database setup** needed
- Pay only for data scanned (not queried successfully)
- Query across multiple formats (CSV, Parquet, JSON, ORC)
- Results cached for fast repeated queries
- Integrates with **Glue Data Catalog**

### Key Characteristics

| Feature | Details |
|---------|---------|
| **Type** | SQL query service (serverless) |
| **Data Source** | S3 objects (files) |
| **Query Language** | Standard SQL (ANSI-SQL) |
| **Cost** | $5 per TB scanned (data, not queries) |
| **Latency** | Seconds for small data, minutes for large |
| **Scale** | Petabytes of data in S3 |
| **Schema** | Defined via Glue Catalog or manual |
| **Serverless** | Yes - no infrastructure to manage |
| **Caching** | Query results cached for 24 hours |
| **Integration** | Glue, Lambda, QuickSight, Jupyter |
| **Partitioning** | Support partition pruning to reduce scans |
| **Output** | CSV, Parquet, ORC to S3 output folder |

### How Athena Works

```
Step 1: Data exists in S3 (raw files)
Step 2: Define table schema (Glue Catalog OR manual)
Step 3: Write SQL query
Step 4: Submit to Athena
Step 5: Athena scans S3 files
Step 6: Process with Presto engine
Step 7: Cache results
Step 8: Return results
Step 9: Results written to S3 output location
Step 10: Pay for data scanned only
```

### Athena Code Examples

```python
import boto3
import pandas as pd

athena_client = boto3.client('athena')
s3_client = boto3.client('s3')

# 1. Create External Table (if not using Glue)
create_table_query = """
CREATE EXTERNAL TABLE IF NOT EXISTS logs (
    timestamp STRING,
    level STRING,
    message STRING,
    user_id STRING
)
PARTITIONED BY (year INT, month INT, day INT)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
LOCATION 's3://my-logs-bucket/logs/'
"""

response = athena_client.start_query_execution(
    QueryString=create_table_query,
    QueryExecutionContext={'Database': 'default'},
    ResultConfiguration={'OutputLocation': 's3://my-query-results/'}
)
query_id = response['QueryExecutionId']
print(f"Query executed: {query_id}")

# 2. Wait for query to complete
waiter = athena_client.get_waiter('query_execution_completed')
waiter.wait(QueryExecutionId=query_id)

# 3. Run analytical query
select_query = """
SELECT 
    year, month, day,
    COUNT(*) as log_count,
    COUNT(CASE WHEN level = 'ERROR' THEN 1 END) as error_count,
    COUNT(DISTINCT user_id) as unique_users
FROM logs
WHERE year = 2024 AND month = 5
GROUP BY year, month, day
ORDER BY year DESC, month DESC, day DESC
"""

response = athena_client.start_query_execution(
    QueryString=select_query,
    QueryExecutionContext={'Database': 'default'},
    ResultConfiguration={'OutputLocation': 's3://my-query-results/'}
)
query_id = response['QueryExecutionId']

# 4. Get query results
import time
while True:
    response = athena_client.get_query_execution(QueryExecutionId=query_id)
    status = response['QueryExecution']['Status']['State']
    
    if status in ['SUCCEEDED', 'FAILED', 'CANCELLED']:
        break
    time.sleep(1)

if status == 'SUCCEEDED':
    # Fetch results from output S3
    response = athena_client.get_query_results(QueryExecutionId=query_id)
    
    # Parse results
    results = []
    for row in response['ResultSet']['Rows'][1:]:  # Skip header
        results.append([cell.get('VarCharValue', '') for cell in row['Data']])
    
    # Convert to DataFrame
    df = pd.DataFrame(results, columns=['year', 'month', 'day', 'log_count', 'error_count', 'unique_users'])
    print(df)

# 5. Query with Partitions (faster, cheaper)
fast_query = """
SELECT 
    level,
    COUNT(*) as count
FROM logs
WHERE year = 2024 AND month = 5 AND day >= 15
GROUP BY level
"""

# 6. Use CTAS (Create Table As Select) for cost savings
ctas_query = """
CREATE TABLE logs_compressed WITH (
    format = 'PARQUET',
    parquet_compression = 'SNAPPY',
    bucketed_by = ARRAY['user_id'],
    bucket_count = 10
) AS
SELECT *
FROM logs
WHERE year = 2024
"""

# 7. Show tables
show_query = "SHOW TABLES"

# 8. Describe table
describe_query = "DESCRIBE logs"

# 9. Query with Common Table Expression (CTE)
complex_query = """
WITH daily_stats AS (
    SELECT 
        year, month, day,
        COUNT(*) as total_logs,
        COUNT(CASE WHEN level = 'ERROR' THEN 1 END) as errors
    FROM logs
    GROUP BY year, month, day
)
SELECT 
    *,
    CAST(errors AS FLOAT) / total_logs * 100 as error_percentage
FROM daily_stats
WHERE error_percentage > 5
ORDER BY error_percentage DESC
"""
```

### Athena With Glue

```python
# Use Glue Catalog for schema
select_from_glue = """
SELECT 
    *
FROM my_database.my_table  -- From Glue Data Catalog
WHERE partition_year = 2024
LIMIT 100
"""

# Query multiple tables
join_query = """
SELECT 
    c.customer_id,
    c.name,
    COUNT(o.order_id) as orders,
    SUM(o.total_amount) as revenue
FROM catalog.customers c
LEFT JOIN catalog.orders o ON c.customer_id = o.customer_id
WHERE c.created_year = 2024
GROUP BY c.customer_id, c.name
HAVING COUNT(o.order_id) > 5
ORDER BY revenue DESC
"""
```

### Use Cases for Athena
✅ **Ad-hoc SQL queries** on S3 data  
✅ **Log analysis** (CloudTrail, access logs)  
✅ **Cost analysis** (query AWS billing data)  
✅ **Data exploration** (before building data warehouse)  
✅ **One-time reports** on historical data  
✅ **Partitioned data queries** (S3 organized by date)  
✅ **Data validation** before loading to database  
✅ **BI tool queries** (QuickSight, Tableau)  

---

## Glue (ETL and Data Catalog)

### What is Glue?
- **Fully managed ETL (Extract, Transform, Load) service**
- **Data Catalog** - centralized metadata repository
- Auto-detects schema from data
- Scales automatically (serverless)
- Runs scheduled jobs or on-demand
- Supports Python, Scala, SQL scripts
- Can **crawl** data sources to auto-discover schema

### Key Characteristics

| Feature | Details |
|---------|---------|
| **Type** | ETL + Data Catalog service |
| **Jobs** | Serverless data processing |
| **Catalog** | Metadata repository for all data |
| **Crawlers** | Auto-discover schema from data |
| **Connectors** | 60+ data sources (S3, RDS, Redshift, etc.) |
| **Transformations** | PySpark, Scala, SQL |
| **Scheduling** | Cron or event-based triggers |
| **Cost** | $0.88 per DPU-hour (compute) |
| **Data Catalog** | Free for first 1M objects |
| **Processing** | Can handle petabytes of data |
| **Version** | Track data versioning |
| **Lineage** | Track data flow between systems |

### Glue Components

| Component | Purpose | Example |
|-----------|---------|---------|
| **Crawler** | Auto-discover schema | RDS table → Catalog |
| **Job** | ETL processing | Extract from S3, transform, load to Redshift |
| **Catalog** | Metadata repository | Tables, columns, data types |
| **Connection** | Link to data sources | RDS connection string |
| **Database** | Logical grouping | "sales_db" contains "orders", "customers" |
| **Table** | Schema definition | "customers" with columns: id, name, email |
| **Partition** | Data organization | Data organized by date (year/month/day) |

### How Glue Works

```
Step 1: Create Crawler
Step 2: Crawler connects to data source (S3, RDS, etc.)
Step 3: Crawler scans sample data
Step 4: Auto-detects schema (column names, types)
Step 5: Creates/updates table in Glue Catalog
Step 6: Schema available for Athena, Redshift, other tools
Step 7: Run Glue Job (ETL)
Step 8: Job reads data via Catalog
Step 9: Transforms data (cleaning, aggregation, joining)
Step 10: Writes to target (S3, Redshift, RDS)
Step 11: Catalog stays updated
```

### Glue Code Examples

```python
import boto3
from awsglue.context import GlueContext
from awsglue.job import Job
from awsglue.transforms import *
from pyspark.sql.functions import *
import sys

glue_client = boto3.client('glue')

# 1. Create Crawler (discovers schema from S3)
glue_client.create_crawler(
    Name='s3-csv-crawler',
    Role='arn:aws:iam::123456789:role/GlueServiceRole',
    DatabaseName='my_database',
    TablePrefix='raw_',
    Targets={
        'S3Targets': [
            {
                'Path': 's3://my-data-bucket/raw/customers/',
                'Exclusions': ['*.tmp', '*.bak']
            }
        ]
    },
    SchemaChangePolicy={
        'UpdateBehavior': 'UPDATE_IN_DATABASE',
        'DeleteBehavior': 'LOG'
    }
)

# 2. Run Crawler
glue_client.start_crawler(Name='s3-csv-crawler')

# 3. Create Glue Job (ETL Python Script)
job_script = """
import sys
from awsglue.transforms import *
from awsglue.utils import getResolvedOptions
from pyspark.context import SparkContext
from awsglue.context import GlueContext
from awsglue.job import Job

# Initialize
args = getResolvedOptions(sys.argv, ['JOB_NAME', 'S3_INPUT', 'S3_OUTPUT'])
sc = SparkContext()
glueContext = GlueContext(sc)
job = Job(glueContext)
job.init(args['JOB_NAME'], args)

# Read from Glue Catalog
customers = glueContext.create_dynamic_frame.from_catalog(
    database='my_database',
    table_name='raw_customers'
)

# Transform data
transformed = ApplyMapping.apply(
    frame=customers,
    mappings=[
        ('cust_id', 'string', 'customer_id', 'bigint'),
        ('cust_name', 'string', 'name', 'string'),
        ('email', 'string', 'email', 'string'),
        ('created', 'string', 'created_date', 'date')
    ]
)

# Filter and clean
filtered = Filter.apply(
    frame=transformed,
    f=lambda x: x['email'] is not None and '@' in x['email']
)

# Write to S3 as Parquet
glueContext.write_dynamic_frame.from_options(
    frame=filtered,
    connection_type='s3',
    format='parquet',
    connection_options={
        'path': 's3://my-data-bucket/processed/customers/'
    }
)

job.commit()
"""

# Save script to S3
s3_client = boto3.client('s3')
s3_client.put_object(
    Bucket='my-scripts-bucket',
    Key='glue/customer-etl.py',
    Body=job_script
)

# Create Glue Job
glue_client.create_job(
    Name='customer-etl-job',
    Role='arn:aws:iam::123456789:role/GlueServiceRole',
    Command={
        'Name': 'glueetl',
        'ScriptLocation': 's3://my-scripts-bucket/glue/customer-etl.py',
        'PythonVersion': '3'
    },
    MaxRetries=1,
    Timeout=2880,  # 48 hours
    GlueVersion='4.0',
    NumberOfWorkers=10,
    WorkerType='G.2X',  # 2 DPU each
    DefaultArguments={
        '--S3_INPUT': 's3://my-data-bucket/raw/customers/',
        '--S3_OUTPUT': 's3://my-data-bucket/processed/customers/'
    },
    Tags={'Environment': 'production', 'Team': 'DataEngineering'}
)

# 4. Run Glue Job
job_run = glue_client.start_job_run(
    JobName='customer-etl-job',
    Arguments={
        '--S3_INPUT': 's3://my-data-bucket/raw/2024-05-15/',
        '--S3_OUTPUT': 's3://my-data-bucket/processed/2024-05-15/'
    }
)
job_run_id = job_run['JobRunId']

# 5. Check Job Status
response = glue_client.get_job_run(
    JobName='customer-etl-job',
    RunId=job_run_id
)
status = response['JobRun']['JobRunState']  # RUNNING, SUCCEEDED, FAILED, etc

# 6. Create Scheduled Trigger
glue_client.put_trigger(
    Name='daily-customer-etl',
    Type='SCHEDULED',
    Schedule='cron(0 2 * * ? *)',  # 2 AM daily
    Actions=[
        {
            'JobName': 'customer-etl-job',
            'Arguments': {
                '--S3_INPUT': 's3://my-data-bucket/raw/',
                '--S3_OUTPUT': 's3://my-data-bucket/processed/'
            }
        }
    ]
)

# 7. Create Event-based Trigger
glue_client.put_trigger(
    Name='s3-upload-trigger',
    Type='EVENT',
    Actions=[
        {'JobName': 'customer-etl-job'}
    ],
    EventBatchingCondition={
        'BatchSize': 1,
        'BatchWindow': 60  # seconds
    }
)

# 8. Get Database
database = glue_client.get_database(Name='my_database')

# 9. Get Table
table = glue_client.get_table(DatabaseName='my_database', Name='raw_customers')
print(f"Table: {table['Table']['Name']}")
print(f"Location: {table['Table']['StorageDescriptor']['Location']}")
print(f"Columns: {[col['Name'] for col in table['Table']['StorageDescriptor']['Columns']]}")

# 10. Search Catalog
search_results = glue_client.search_tables(
    CatalogId='123456789',
    SearchText='customer'
)
```

### Glue PySpark Job Example

```python
# This script runs inside Glue Job
import sys
from awsglue.transforms import *
from awsglue.utils import getResolvedOptions
from pyspark.context import SparkContext
from awsglue.context import GlueContext
from awsglue.job import Job
from pyspark.sql.functions import *

# Get job parameters
args = getResolvedOptions(
    sys.argv, 
    ['JOB_NAME', 'INPUT_DATABASE', 'OUTPUT_BUCKET']
)

# Initialize Glue/Spark
sc = SparkContext()
glueContext = GlueContext(sc)
spark = glueContext.spark_session
job = Job(glueContext)
job.init(args['JOB_NAME'], args)

# Read from multiple sources in Catalog
customers_df = glueContext.create_dynamic_frame.from_catalog(
    database=args['INPUT_DATABASE'],
    table_name='customers'
).toDF()

orders_df = glueContext.create_dynamic_frame.from_catalog(
    database=args['INPUT_DATABASE'],
    table_name='orders'
).toDF()

# Data transformation
# 1. Join
merged = customers_df.join(
    orders_df,
    customers_df.customer_id == orders_df.customer_id,
    'inner'
)

# 2. Filter
high_value = merged.filter(merged.order_amount > 1000)

# 3. Aggregation
summary = high_value.groupBy('customer_id', 'customer_name').agg(
    count('order_id').alias('order_count'),
    sum('order_amount').alias('total_spent'),
    avg('order_amount').alias('avg_order_value')
)

# 4. Add computed columns
with_metrics = summary.withColumn(
    'customer_tier',
    when(col('total_spent') > 10000, 'Gold')
    .when(col('total_spent') > 5000, 'Silver')
    .otherwise('Bronze')
)

# 5. Write results
output_path = f"s3://{args['OUTPUT_BUCKET']}/customer_summary/"
with_metrics.write.mode('overwrite').format('parquet').save(output_path)

# 6. Update Glue Catalog with results
from awsglue.catalog import create_table_if_not_exists
glueContext.write_dynamic_frame.from_options(
    frame=DynamicFrame.fromDF(with_metrics, glueContext, 'result'),
    connection_type='s3',
    format='parquet',
    connection_options={'path': output_path},
    format_options={'compression': 'snappy'}
)

job.commit()
```

### Use Cases for Glue
✅ **Auto-discover schema** (crawlers)  
✅ **ETL pipelines** (extract, transform, load)  
✅ **Data cleaning** (remove duplicates, fix formats)  
✅ **Data integration** (combine multiple sources)  
✅ **Scheduled jobs** (nightly batch processing)  
✅ **Data cataloging** (central metadata repository)  
✅ **Data lineage** (track data flow)  
✅ **Format conversion** (CSV → Parquet)  

---

## How They Work Together

### Workflow

```
Raw Data (S3)
    ↓
Glue Crawler
├─ Discovers schema
├─ Creates table in Catalog
└─ Defines partitions
    ↓
Glue Job (ETL)
├─ Reads from Catalog
├─ Transforms data
├─ Cleans & validates
└─ Writes back to S3 (Parquet)
    ↓
Athena
├─ Queries transformed data
├─ Uses Glue Catalog schema
└─ Returns results fast
    ↓
BI Tools (QuickSight, Tableau)
├─ Visualize results
└─ Create dashboards
```

### Example Pipeline

```
Architecture:
Step 1: Application generates logs to S3
        └─ s3://logs/2024/05/15/app-logs.csv

Step 2: Glue Crawler runs daily (2 AM)
        └─ Discovers CSV schema
        └─ Creates table "app_logs" in Catalog
        └─ Adds partition: year=2024, month=05, day=15

Step 3: Glue Job runs after Crawler completes
        └─ Reads raw logs from S3
        └─ Cleans data (remove duplicates, fix formats)
        └─ Converts CSV to Parquet (better compression)
        └─ Writes to s3://processed-logs/2024/05/15/

Step 4: Athena user runs query
        SELECT level, COUNT(*) 
        FROM processed_logs 
        WHERE year=2024 AND month=05 AND day=15
        GROUP BY level

        └─ Only scans Parquet files (small due to compression)
        └─ Results cached for 24 hours
        └─ Returns in seconds

Step 5: QuickSight dashboard visualizes
        └─ Connects to Athena
        └─ Auto-refreshes daily
        └─ Shows error trends
```

---

## Comparison Table

| Aspect | Athena | Glue |
|--------|--------|------|
| **Purpose** | Query data | Process & catalog data |
| **Type** | SQL query engine | ETL + metadata |
| **Serverless** | Yes | Yes |
| **Schema Discovery** | Manual or from Catalog | Auto via Crawler |
| **Data Processing** | Queries only | Transforms, cleans, converts |
| **Best For** | Ad-hoc queries | Scheduled transformations |
| **Learning Curve** | Easy (SQL) | Moderate (PySpark) |
| **Output** | Query results | Transformed files + Catalog |
| **Scaling** | Automatic | Automatic (DPU-based) |
| **Cost** | $5/TB scanned | $0.88/DPU-hour + Catalog |
| **Integration** | Glue Catalog | 60+ data sources |
| **Performance** | Good for partitioned data | Excellent for large volumes |
| **Use Case** | Ad-hoc analysis, reporting | Batch ETL, data preparation |
| **Scheduling** | Manual or Lambda triggers | Built-in scheduling |

---

## When to Use What

### Use **Athena** When:
1. ✅ Need **SQL queries** on S3 data
2. ✅ **Ad-hoc analysis** (one-time questions)
3. ✅ Quick **data exploration**
4. ✅ **Cost-conscious** for infrequent queries
5. ✅ Data already in **consistent format**
6. ✅ Need results in **seconds/minutes**
7. ✅ Integrating with **BI tools**
8. ✅ **Log analysis** (CloudTrail, access logs)

### Use **Glue** When:
1. ✅ **Recurring ETL** jobs (daily, hourly)
2. ✅ Need to **clean and transform** data
3. ✅ **Format conversion** (CSV → Parquet)
4. ✅ **Auto-discover schema** with crawlers
5. ✅ Complex **multi-step pipelines**
6. ✅ **Join data** from multiple sources
7. ✅ Large-scale data processing
8. ✅ Need **scheduled jobs** with dependencies

### Use **Both Together** When:
1. ✅ **Data pipeline** → Glue transforms, Athena queries
2. ✅ Raw data needs **cleaning** before analysis
3. ✅ Want to **query frequently** after ETL
4. ✅ Need central **data catalog**

---

## Real-World Scenarios

### Scenario 1: Web Application Log Analysis

```
Architecture:
Application logs → S3
    │
    └─ s3://logs/app-logs/
       2024/05/15/
       2024/05/16/
       2024/05/17/

Glue Setup:
1. Crawler: "log-crawler"
   └─ Crawls s3://logs/app-logs/
   └─ Creates table: "app_logs"
   └─ Partitions: year, month, day, hour

2. Crawler runs: Every day at 2:00 AM
   └─ Finds new log files
   └─ Updates partitions

3. Glue Job: "log-cleaner"
   └─ Runs after crawler
   └─ Reads raw logs (JSON)
   └─ Cleans: remove errors, fix timestamps
   └─ Converts to Parquet
   └─ Outputs to s3://processed-logs/

Athena Queries:
1. Find errors in last 24 hours
   SELECT timestamp, level, message
   FROM app_logs
   WHERE year = 2024 AND month = 5 AND day = 17
   AND level = 'ERROR'
   
   └─ Cost: ~$0.10 (if 20 GB scanned)

2. Error rate by hour
   SELECT hour, 
      COUNT(*) as total,
      COUNT(CASE WHEN level = 'ERROR' THEN 1 END) as errors,
      CAST(errors AS FLOAT) / total * 100 as error_rate
   FROM app_logs
   WHERE year = 2024 AND month = 5 AND day >= 15
   GROUP BY hour
   ORDER BY error_rate DESC

Cost Optimization:
- Glue: Convert JSON to Parquet (90% smaller)
- Athena: Partition by date (scan only needed days)
- Result: 10x cheaper queries
```

### Scenario 2: Customer Data Pipeline

```
Data Sources:
├─ PostgreSQL (RDS) → Customers table
├─ S3 → Purchase events
├─ DynamoDB → User sessions
└─ API → Latest promotions

Glue Crawler connects to each:
1. RDS Crawler
   └─ Extracts: customers, orders, products
   └─ Creates Catalog tables

2. S3 Crawler
   └─ Crawls purchase events
   └─ Auto-discovers: date, amount, product_id

3. Glue Job: "customer-enrichment"
   Reads:
   ├─ RDS: customers, orders (via Catalog)
   ├─ S3: events (via Catalog)
   └─ DynamoDB: sessions
   
   Transforms:
   ├─ Join customers + orders + events
   ├─ Calculate: lifetime_value, avg_purchase
   ├─ Add: session_count from DynamoDB
   └─ Apply promotions
   
   Outputs:
   └─ s3://analytics/customer-metrics/
      Format: Parquet
      Partitions: year, month, day

Athena User Queries:
SELECT *
FROM customer_metrics
WHERE lifetime_value > 10000
ORDER BY lifetime_value DESC

Result: Top customers with enriched data
```

### Scenario 3: Data Warehouse Preparation

```
Raw Data Lake (S3)
└─ Unstructured, various formats
   ├─ CSV files
   ├─ JSON logs
   └─ Parquet exports

Glue Crawlers (Auto-discovery)
└─ Crawl all files
└─ Create 100+ tables in Catalog
└─ Each crawler runs daily
└─ Discovers new data automatically

Glue Jobs (Transformation)
└─ Clean data
└─ Fix data types
└─ Remove nulls
└─ Standardize formats
└─ Output: Parquet partitioned

Data Warehouse (Redshift)
└─ Load cleaned data from S3
└─ Optimized schema
└─ Indexes for fast queries

Athena (Exploration)
└─ Quick queries on processed data
└─ Ad-hoc analysis
└─ Data quality checks before Redshift

Flow:
Raw S3 → Glue (clean) → Processed S3 → Athena (validate) → Redshift (warehouse)
```

### Scenario 4: Cost Analysis Pipeline

```
Data Source: AWS Billing Data (S3)
├─ Detailed billing reports
├─ Updated daily to S3
└─ CSV format (large files)

Step 1: Glue Crawler
├─ Runs daily: 1 AM
├─ Discovers billing schema
├─ Partitions: year/month/day

Step 2: Glue Job (cleanup)
├─ Removes duplicates
├─ Converts to Parquet
├─ Compresses (gzip)
├─ 80% size reduction!

Step 3: Athena Analysis
Query: Daily spend by service
SELECT 
    DATE(usage_date) as date,
    product_name,
    ROUND(SUM(unblended_cost), 2) as daily_cost,
    ROUND(SUM(usage_quantity), 2) as usage
FROM billing_data
WHERE year = 2024 AND month = 5
GROUP BY 1, 2
ORDER BY daily_cost DESC

Result: Cost trends by service, days

Step 4: QuickSight Dashboard
├─ Connects to Athena
├─ Visualizes costs
├─ Alerts when cost spikes
└─ Auto-refreshes daily

Cost Benefit:
- Original CSV: 10 GB → $50 per query
- After Glue: Parquet 2 GB → $10 per query
- Annual savings: $14,000+ (assuming 1 query/day)
```

---

## Interview Q&A

### Q1: What's the difference between Athena and Glue?
**A**: **Athena** is for **querying** S3 data with SQL (ad-hoc analysis). **Glue** is for **transforming** data (ETL) and managing metadata. Use Glue to prepare data, then Athena to query it.

### Q2: When would I use Glue over Lambda for ETL?
**A**: Glue when processing **large volumes** (petabytes) - it auto-scales. Lambda for **simple transformations** and **less frequent** jobs. Glue provides better data integration and metadata management.

### Q3: How much does Athena cost?
**A**: $5 per TB of data **scanned** (not processed successfully). Example: Query 500 GB = $2.50. Partition pruning and Parquet format reduce scans significantly.

### Q4: What's a Glue crawler?
**A**: A crawler **auto-discovers** data structure by scanning sample data. It creates tables in the Glue Data Catalog with columns and types detected automatically.

### Q5: Can Athena join data from different S3 folders?
**A**: Yes! If both are registered as tables in Glue Catalog. Athena can join them using standard SQL.

### Q6: What's the Glue Data Catalog?
**A**: Central **metadata repository** for all your data. Contains table definitions (schema), partitions, locations. Shared by Athena, Redshift, Lambda, Glue jobs.

### Q7: How do I optimize Athena query cost?
**A**: 
1. Partition data by date (scan only needed partitions)
2. Convert to Parquet/ORC (90% smaller than CSV)
3. Use projection (Athena automatically prunes)
4. Compress files (GZIP, SNAPPY)

### Q8: Can Glue crawlers detect schema changes?
**A**: Yes! Crawlers can update tables as data changes. Configure `UpdateBehavior` to handle new columns, deleted columns, etc.

### Q9: What's the difference between Glue Streaming ETL and Batch?
**A**: **Batch** processes data in chunks (daily, hourly). **Streaming** processes real-time data (millisecond latency). Use streaming for IoT sensors, real-time logs.

### Q10: Can I schedule Athena queries?
**A**: Not directly, but use **Lambda + CloudWatch Events** to run Athena queries on schedule, or use **QuickSight** for scheduled reports.

---

## Decision Flow Chart

```
START: Data Analytics Need?
│
├─ Do you need to query existing data with SQL?
│  ├─ YES → Athena ✓
│  └─ NO → Continue
│
├─ Do you need to transform/clean data first?
│  ├─ YES → Glue ✓
│  └─ NO → Athena
│
├─ Is this a recurring job?
│  ├─ YES → Glue (scheduled jobs)
│  └─ NO → Athena (ad-hoc queries)
│
├─ Processing large volumes (> 1 TB)?
│  ├─ YES → Glue (for transform), then Athena
│  └─ NO → Athena directly
│
└─ Need to discover schema automatically?
   └─ YES → Glue Crawler ✓
```

---

## Key Takeaways

1. **Athena** = SQL queries on S3 data ($5/TB scanned)
2. **Glue** = ETL transformation + metadata catalog ($0.88/DPU-hour)
3. **Crawlers** = Auto-discover schema from any data source
4. **Data Catalog** = Central metadata repository
5. **Cost savings** = Convert CSV → Parquet (10x reduction)
6. **Together** = Raw data → Glue transform → Athena query → BI dashboard
