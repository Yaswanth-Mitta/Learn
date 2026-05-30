# AWS Database Services: DynamoDB vs RDS

## Table of Contents
1. [RDS (Relational Database Service)](#rds)
2. [DynamoDB (NoSQL Database)](#dynamodb)
3. [Comparison Table](#comparison)
4. [When to Use What](#when-to-use)
5. [Real-World Scenarios](#real-world-scenarios)

---

## RDS (Relational Database Service)

### What is RDS?
- **Managed relational database** service
- Takes care of **backups, patching, replication**
- Supports multiple DB engines (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB)
- **ACID compliance** - data integrity guaranteed
- Structured data with **predefined schema**
- Good for **complex queries** and **reporting**

### Key Characteristics

| Feature | Details |
|---------|---------|
| **Type** | Relational (SQL) database |
| **Data Model** | Tables with rows/columns, predefined schema |
| **Scalability** | Vertical (bigger instance) or read replicas |
| **Storage** | Up to 64 TiB |
| **Availability** | 99.95% with Multi-AZ |
| **Backup** | Automated daily, point-in-time restore |
| **Engines** | MySQL, PostgreSQL, Oracle, SQL Server, MariaDB |
| **Pricing** | Instance size + storage + data transfer |
| **ACID** | Full compliance (Atomicity, Consistency, Isolation, Durability) |
| **Consistency** | Strong consistency |
| **Queries** | Complex joins, aggregations, subqueries |
| **Concurrent Users** | Thousands of connections |
| **Cost** | $0.014/hour (db.t3.micro) + storage |

### RDS Instance Types

| Class | Use Case | vCPU | Memory | Cost |
|-------|----------|------|--------|------|
| **db.t3.micro** | Testing, low traffic | 1 | 1 GB | $0.014/hr |
| **db.t3.small** | Small app | 2 | 2 GB | $0.028/hr |
| **db.m5.large** | General purpose | 2 | 8 GB | $0.161/hr |
| **db.m5.2xlarge** | High traffic | 8 | 32 GB | $0.644/hr |
| **db.r5.large** | Memory optimized | 2 | 16 GB | $0.321/hr |
| **db.r5.4xlarge** | Data warehouse | 16 | 128 GB | $2.568/hr |

### How RDS Works

```
Step 1: Choose database engine and instance type
Step 2: AWS manages installation and patching
Step 3: Connect via SQL client (mysql, psql, etc.)
Step 4: Create databases and tables with schema
Step 5: Insert, query, update data using SQL
Step 6: AWS handles automated backups
Step 7: Read replicas for read scaling
Step 8: Multi-AZ for high availability
```

### RDS Code Examples

```python
import boto3
import pymysql

rds_client = boto3.client('rds')

# 1. Create RDS Instance
response = rds_client.create_db_instance(
    DBInstanceIdentifier='my-database',
    Engine='mysql',  # or 'postgres', 'mariadb', 'oracle-ee', 'sqlserver-ex'
    DBInstanceClass='db.t3.micro',
    MasterUsername='admin',
    MasterUserPassword='SecurePassword123!',
    AllocatedStorage=20,  # GB
    StorageType='gp3',  # General Purpose SSD
    StorageEncrypted=True,
    VpcSecurityGroupIds=['sg-xxxxx'],
    DBSubnetGroupName='my-db-subnet-group',
    MultiAZ=True,  # High availability
    BackupRetentionPeriod=7,  # Days
    PreferredBackupWindow='03:00-04:00',  # UTC
    PreferredMaintenanceWindow='sun:04:00-sun:05:00',
    EnableCloudwatchLogsExports=['error', 'general', 'slowquery'],
    EnableIAMDatabaseAuthentication=True,
    Tags=[
        {'Key': 'Name', 'Value': 'production-db'},
        {'Key': 'Environment', 'Value': 'production'}
    ]
)
endpoint = response['DBInstance']['Endpoint']

# 2. Wait for DB to be available
waiter = rds_client.get_waiter('db_instance_available')
waiter.wait(DBInstanceIdentifier='my-database')
print("Database is ready")

# 3. Create Read Replica (for read scaling)
rds_client.create_db_instance_read_replica(
    DBInstanceIdentifier='my-database-replica',
    SourceDBInstanceIdentifier='my-database'
)

# 4. Connect and Query Database
connection = pymysql.connect(
    host=endpoint['Address'],
    user='admin',
    password='SecurePassword123!',
    database='myapp'
)

cursor = connection.cursor()

# Create table
cursor.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id INT AUTO_INCREMENT PRIMARY KEY,
        email VARCHAR(255) UNIQUE NOT NULL,
        name VARCHAR(255),
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    )
""")

# Insert data
cursor.execute("""
    INSERT INTO users (email, name) VALUES (%s, %s)
""", ('john@example.com', 'John Doe'))

# Query data
cursor.execute("SELECT * FROM users WHERE email = %s", ('john@example.com',))
result = cursor.fetchone()
print(f"User: {result}")

# Complex query
cursor.execute("""
    SELECT u.name, COUNT(o.id) as order_count
    FROM users u
    LEFT JOIN orders o ON u.id = o.user_id
    WHERE u.created_at > DATE_SUB(NOW(), INTERVAL 30 DAY)
    GROUP BY u.id
    ORDER BY order_count DESC
""")
results = cursor.fetchall()

connection.commit()
connection.close()

# 5. Create Manual Snapshot
rds_client.create_db_snapshot(
    DBSnapshotIdentifier='pre-migration-snapshot',
    DBInstanceIdentifier='my-database'
)

# 6. Enable Automatic Backups
rds_client.modify_db_instance(
    DBInstanceIdentifier='my-database',
    BackupRetentionPeriod=30,
    ApplyImmediately=True
)

# 7. Get DB Instance Details
response = rds_client.describe_db_instances(
    DBInstanceIdentifier='my-database'
)
db_instance = response['DBInstances'][0]
print(f"Status: {db_instance['DBInstanceStatus']}")
print(f"Endpoint: {db_instance['Endpoint']['Address']}")
print(f"Engine: {db_instance['Engine']} {db_instance['EngineVersion']}")
```

### Use Cases for RDS
✅ **Traditional business applications** (CRM, ERP, accounting)  
✅ **Complex transactions** (banking, financial systems)  
✅ **Complex queries and reporting** (analytics dashboards)  
✅ **Multi-table joins** and aggregations  
✅ **Data integrity critical** (ACID compliance needed)  
✅ **Existing SQL applications** (lift and shift)  
✅ **Real-time reporting** on structured data  

---

## DynamoDB (NoSQL Database)

### What is DynamoDB?
- **Serverless NoSQL database** - fully managed
- **Key-value and document** store
- **No provisioning** - scales automatically
- **Extremely fast** (single-digit milliseconds)
- **Flexible schema** - each item can have different attributes
- **Pay-per-request** or provisioned throughput
- No joins - data is **denormalized**

### Key Characteristics

| Feature | Details |
|---------|---------|
| **Type** | NoSQL (key-value + document) |
| **Data Model** | Items (documents) with attributes |
| **Scalability** | Unlimited - auto-scaling |
| **Throughput** | Up to millions of operations/sec |
| **Storage** | Unlimited (practical: petabytes) |
| **Latency** | < 10 milliseconds (99th percentile) |
| **Availability** | 99.99% (99.999% with Global Tables) |
| **Consistency** | Eventual or Strong (configurable) |
| **Schema** | Flexible - no predefined columns |
| **Transactions** | ACID transactions (up to 25 items) |
| **Pricing** | Write/read units OR on-demand |
| **Backup** | Point-in-time restore (35 days) |
| **Replication** | Multi-region with Global Tables |

### DynamoDB Pricing Models

| Model | Best For | Cost |
|-------|----------|------|
| **Provisioned** | Predictable, steady traffic | $0.47 per million writes |
| **On-Demand** | Unpredictable, sparse traffic | $1.25 per million writes |
| **Reserved** | Long-term, known workload | 30-50% discount |

### How DynamoDB Works

```
Step 1: Create table with partition key (+ sort key optional)
Step 2: Set read/write capacity (provisioned) or on-demand
Step 3: Put/Get/Update items (documents)
Step 4: Query by partition key + optional sort key
Step 5: Scan (all items) if needed
Step 6: Use indexes for alternative access patterns
Step 7: Global Secondary Index for different queries
```

### DynamoDB Code Examples

```python
import boto3
import json
from decimal import Decimal

dynamodb = boto3.resource('dynamodb')
client = boto3.client('dynamodb')

# 1. Create Table
table_response = client.create_table(
    TableName='Users',
    KeySchema=[
        {'AttributeName': 'user_id', 'KeyType': 'HASH'},  # Partition key
        {'AttributeName': 'created_at', 'KeyType': 'RANGE'}  # Sort key
    ],
    AttributeDefinitions=[
        {'AttributeName': 'user_id', 'AttributeType': 'S'},  # String
        {'AttributeName': 'created_at', 'AttributeType': 'N'},  # Number
        {'AttributeName': 'email', 'AttributeType': 'S'}
    ],
    BillingMode='PAY_PER_REQUEST',  # On-demand (or 'PROVISIONED')
    GlobalSecondaryIndexes=[
        {
            'IndexName': 'email-index',
            'KeySchema': [
                {'AttributeName': 'email', 'KeyType': 'HASH'}
            ],
            'Projection': {'ProjectionType': 'ALL'},
            'ProvisionedThroughput': {
                'ReadCapacityUnits': 5,
                'WriteCapacityUnits': 5
            }
        }
    ],
    StreamSpecification={
        'StreamViewType': 'NEW_AND_OLD_IMAGES'
    }
)

# 2. Get Table Reference
table = dynamodb.Table('Users')

# 3. Put Item (Insert/Upsert)
table.put_item(
    Item={
        'user_id': '12345',
        'created_at': 1685011200,
        'email': 'john@example.com',
        'name': 'John Doe',
        'age': 30,
        'tags': ['developer', 'python'],
        'address': {
            'street': '123 Main St',
            'city': 'New York',
            'zip': '10001'
        }
    }
)

# 4. Get Item (by primary key)
response = table.get_item(
    Key={
        'user_id': '12345',
        'created_at': 1685011200
    }
)
item = response['Item']
print(f"User: {item['name']}")

# 5. Query (by partition key)
response = table.query(
    KeyConditionExpression='user_id = :uid',
    ExpressionAttributeValues={
        ':uid': '12345'
    }
)
items = response['Items']

# 6. Query with Sort Key Range
response = table.query(
    KeyConditionExpression='user_id = :uid AND created_at BETWEEN :start AND :end',
    ExpressionAttributeValues={
        ':uid': '12345',
        ':start': 1685000000,
        ':end': 1685100000
    }
)

# 7. Query using Global Secondary Index
response = table.query(
    IndexName='email-index',
    KeyConditionExpression='email = :email',
    ExpressionAttributeValues={
        ':email': 'john@example.com'
    }
)

# 8. Scan (get all items - use carefully!)
response = table.scan(
    FilterExpression='age > :age',
    ExpressionAttributeValues={
        ':age': 25
    }
)

# 9. Update Item
table.update_item(
    Key={
        'user_id': '12345',
        'created_at': 1685011200
    },
    UpdateExpression='SET #age = :age, #tags = :tags',
    ExpressionAttributeNames={
        '#age': 'age',
        '#tags': 'tags'
    },
    ExpressionAttributeValues={
        ':age': 31,
        ':tags': ['developer', 'python', 'aws']
    }
)

# 10. Delete Item
table.delete_item(
    Key={
        'user_id': '12345',
        'created_at': 1685011200
    }
)

# 11. Batch Get Items
response = dynamodb.batch_get_item(
    RequestItems={
        'Users': {
            'Keys': [
                {'user_id': '12345', 'created_at': 1685011200},
                {'user_id': '67890', 'created_at': 1685011201}
            ]
        }
    }
)

# 12. Transactional Write (ACID)
dynamodb.batch_write_item(
    RequestItems={
        'Users': [
            {
                'PutRequest': {
                    'Item': {
                        'user_id': '11111',
                        'created_at': 1685011200,
                        'name': 'Alice'
                    }
                }
            },
            {
                'DeleteRequest': {
                    'Key': {
                        'user_id': '22222',
                        'created_at': 1685011200
                    }
                }
            }
        ]
    }
)

# 13. Enable Time to Live (auto-delete)
client.update_time_to_live(
    TableName='Users',
    TimeToLiveSpecification={
        'AttributeName': 'expiration_time',
        'Enabled': True
    }
)
```

### Use Cases for DynamoDB
✅ **Real-time applications** (chat, notifications, gaming)  
✅ **Mobile applications** (offline sync with AppSync)  
✅ **Session storage** (web session management)  
✅ **IoT data** (time-series sensor data)  
✅ **Real-time recommendations** (product suggestions)  
✅ **User profiles** (flexible attributes per user)  
✅ **Counters and leaderboards** (gaming)  
✅ **Caching layer** (before querying RDS)  

---

## Comparison Table

| Aspect | RDS | DynamoDB |
|--------|-----|----------|
| **Type** | Relational (SQL) | NoSQL (Key-Value) |
| **Schema** | Predefined, fixed | Flexible, dynamic |
| **Scaling** | Vertical + read replicas | Horizontal, auto-scaling |
| **Consistency** | Strong (ACID) | Eventual or Strong (configurable) |
| **Throughput** | High for complex queries | Millions of operations/sec |
| **Latency** | 10-100ms | <10ms typically |
| **Queries** | Complex joins, subqueries | Simple key lookups, range queries |
| **Transactions** | Full ACID | ACID (up to 25 items) |
| **Cost** | Instance + storage (always on) | Per request OR provisioned |
| **Management** | Managed but some admin | Fully serverless |
| **Best For** | Traditional applications | Real-time, high-scale apps |
| **Data Size** | Up to 64 TiB | Unlimited (practical petabytes) |
| **Backup** | Automated + snapshots | Point-in-time + Global Tables |
| **Learning Curve** | Easy (SQL) | Moderate (different mindset) |
| **Pricing** | $0.014/hr + $0.115/GB/month | $0.47/million writes + $0.095/million reads |

---

## When to Use What

### Use **RDS** When:
1. ✅ Need **complex queries** with joins and aggregations
2. ✅ **Data integrity critical** (ACID compliance required)
3. ✅ Migrating from **existing SQL database**
4. ✅ Multiple related tables needed
5. ✅ **Reporting and analytics** on structured data
6. ✅ Need **transactions** across multiple rows
7. ✅ Data has **strict schema** and relationships
8. ✅ Using **ORM frameworks** (SQLAlchemy, Django ORM)
9. ✅ Small to medium databases (< 1 TB)

### Use **DynamoDB** When:
1. ✅ Need **massive scale** (millions of operations/sec)
2. ✅ **Real-time applications** (latency critical)
3. ✅ **Flexible schema** - different items have different attributes
4. ✅ Simple access patterns (**key lookups**)
5. ✅ **Mobile apps** with offline sync
6. ✅ **IoT applications** with high write volume
7. ✅ **Serverless** - don't want to manage database
8. ✅ **Unpredictable traffic** - pay-per-request
9. ✅ **Global applications** - multi-region replication

---

## Real-World Scenarios

### Scenario 1: E-Commerce Platform

```
Architecture:
┌─────────────────────────────────────────┐
│         User Request                    │
└─────────────────────────────────────────┘
         │              │              │
         ↓              ↓              ↓
    ┌─────────┐  ┌──────────┐  ┌────────────┐
    │ Product │  │ Shopping │  │ Order      │
    │ Catalog │  │ Cart     │  │ History    │
    │ (RDS)   │  │(DynamoDB)│  │ (RDS)      │
    └─────────┘  └──────────┘  └────────────┘

RDS (Relational):
- Products table (structured catalog)
- Categories with relationships
- Orders table with complex joins
- Customers with addresses
- Inventory with transactions

DynamoDB (NoSQL):
- Shopping cart (user_id as partition key)
- Session storage (session_id as key)
- Product reviews (denormalized)
- Real-time analytics counters
- User activity tracking

Why Split?
- RDS: Product data is structured, needs ACID
- DynamoDB: Cart is temporary, needs fast access
```

### Scenario 2: Real-Time Gaming Leaderboard

```
Architecture:
┌─────────────────────────────────────────┐
│         Player plays game                │
│         Scores: 1000 points              │
└─────────────────────────────────────────┘
         ↓
    ┌─────────────────────────────────────┐
    │ DynamoDB Stream                     │
    │ Captures all writes in real-time    │
    └─────────────────────────────────────┘
         ↓
    ┌─────────────────────────────────────┐
    │ Lambda Trigger                      │
    │ Updates leaderboard                 │
    │ Updates player stats                │
    └─────────────────────────────────────┘
         ↓
    ┌─────────────────────────────────────┐
    │ DynamoDB Global Secondary Index     │
    │ Leaderboard (score DESC)            │
    └─────────────────────────────────────┘
         ↓
    ┌─────────────────────────────────────┐
    │ Players view leaderboard            │
    │ Fast lookup by rank                 │
    └─────────────────────────────────────┘

DynamoDB advantages:
- Millions of concurrent players
- < 10ms latency for leaderboard lookup
- Auto-scales with traffic
- Pay only for reads/writes used
- Real-time streams for triggers
```

### Scenario 3: Analytics Dashboard

```
RDS:
┌────────────────────────────────────┐
│ Operational Database               │
│ • OLTP (Online Transaction)        │
│ • Real-time transactions           │
│ • Current state of business        │
│ • Normalized schema                │
│ • Users, Orders, Payments table    │
└────────────────────────────────────┘
         ↓ (ETL extract)
    ┌────────────────────────────────────┐
    │ Data Warehouse (RDS Large)         │
    │ • OLAP (Online Analytical)         │
    │ • Denormalized schema              │
    │ • Historical data                  │
    │ • Fact/Dimension tables            │
    │ • Optimized for reporting          │
    └────────────────────────────────────┘
         ↓ (Query)
    ┌────────────────────────────────────┐
    │ Analytics Dashboard                │
    │ Complex queries, joins, agg        │
    │ Monthly/yearly reports             │
    └────────────────────────────────────┘

Why RDS for analytics?
- Structured business data
- Complex JOIN operations
- Consistent aggregations needed
- SQL is ideal for reporting
- Can run expensive queries on separate instance
```

### Scenario 4: Social Media App

```
Data Model:
┌─────────────────────────────────────┐
│ RDS (Structured)                    │
├─────────────────────────────────────┤
│ • Users (profile, auth)             │
│ • Relationships (follow, block)     │
│ • Messages (conversations)          │
│ • Account settings                  │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ DynamoDB (Real-time)                │
├─────────────────────────────────────┤
│ • Posts (user_id, timestamp)        │
│ • Activity feed (denormalized)      │
│ • Notifications (TTL = 30 days)     │
│ • Real-time counters (likes count)  │
│ • Session cache                     │
└─────────────────────────────────────┘

Query Examples:
1. Get user profile → RDS (one lookup)
2. Get user's posts → DynamoDB (fast, key lookup)
3. Get followers → RDS (complex relationship query)
4. Get activity feed → DynamoDB (denormalized, fast)
5. Search users → RDS (complex WHERE)
6. Increment post likes → DynamoDB (atomic counter)
```

---

## Interview Q&A

### Q1: When would you use RDS over DynamoDB?
**A**: Use RDS when you need **complex queries with joins**, **data integrity** is critical, or you have **structured, relational data**. Example: E-commerce orders need customers, items, transactions - use RDS.

### Q2: What's the cost difference?
**A**: 
- RDS: $0.014/hr (t3.micro) + storage ($0.115/GB/month)
- DynamoDB: $0.47/million writes, $0.095/million reads

### Q3: Can DynamoDB do joins like SQL?
**A**: No, DynamoDB doesn't support joins. You denormalize data (duplicate info) or make multiple queries in application code.

### Q4: What if my DynamoDB table is full?
**A**: DynamoDB **auto-scales** - there's no "full". It automatically handles more data and throughput.

### Q5: Is DynamoDB NoSQL?
**A**: Yes, it's NoSQL. But DynamoDB has **transactions** now (4 operations, ACID) - not true SQL transactions, but similar guarantees.

### Q6: Can I migrate from RDS to DynamoDB?
**A**: Partly - you'd need to redesign. RDS → DynamoDB requires changing schema and queries. Usually keep both for different use cases.

### Q7: What's a partition key and sort key?
**A**: **Partition key** = how DynamoDB distributes data (like `user_id`). **Sort key** = orders items within partition (like `created_at`). Together they form unique primary key.

### Q8: How do I backup DynamoDB?
**A**: On-demand backups (manual), continuous backups (point-in-time), or Global Tables (multi-region replication).

### Q9: What's eventual consistency?
**A**: DynamoDB replicates across multiple servers. "Eventual" means a read might return old data before replication completes (milliseconds). "Strong" means always latest data (slightly slower).

### Q10: When would I use RDS read replicas?
**A**: To scale **read-heavy** workloads. Replicas are copies for reading only, don't take writes. Good for reports and dashboards not needing fresh data.

---

## Decision Flow Chart

```
START: Which database?
│
├─ Is data highly structured with relationships?
│  ├─ YES → RDS ✓
│  └─ NO → Continue
│
├─ Need complex queries with joins?
│  ├─ YES → RDS ✓
│  └─ NO → Continue
│
├─ Need to scale to millions of operations/sec?
│  ├─ YES → DynamoDB ✓
│  └─ NO → RDS likely fine
│
├─ Is schema flexible/changing?
│  ├─ YES → DynamoDB ✓
│  └─ NO → RDS structured
│
├─ Real-time app (gaming, chat)?
│  └─ Use DynamoDB
│
└─ Traditional app (banking, CRM)?
   └─ Use RDS
```

---

## Key Takeaways

1. **RDS** = SQL, ACID, complex queries, structured data
2. **DynamoDB** = NoSQL, fast, flexible, scales infinitely
3. **Use RDS for** operational data, transactions, reporting
4. **Use DynamoDB for** real-time, high-scale, flexible schema
5. **Use both** - they solve different problems!
