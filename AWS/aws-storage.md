# AWS Storage Services: S3 vs EFS

## Table of Contents
1. [S3 (Simple Storage Service)](#s3)
2. [EFS (Elastic File System)](#efs)
3. [Comparison Table](#comparison)
4. [When to Use What](#when-to-use)
5. [Real-World Scenarios](#real-world-scenarios)

---

## S3 (Simple Storage Service)

### What is S3?
- **Object storage service** for storing files and data
- Stores data as **objects** (files) in **buckets** (containers)
- **Unlimited scalability** with high durability (99.999999999%)
- **Regional service** with global access
- Designed for **read-heavy workloads** and **archival**
- Pay only for what you store

### Key Characteristics

| Feature | Details |
|---------|---------|
| **Storage Type** | Object storage (blobs/files) |
| **Access Pattern** | HTTP/HTTPS RESTful API |
| **Scalability** | Unlimited storage capacity |
| **Durability** | 99.999999999% (11 nines) |
| **Availability** | 99.99% (Standard) to 99.9% |
| **Latency** | Milliseconds (for retrieval) |
| **File Size** | Up to 5 TB per object |
| **Pricing** | Storage + requests + data transfer |
| **Versioning** | Supported |
| **Access Control** | IAM, Bucket policies, ACLs |
| **Encryption** | SSE-S3, SSE-KMS, SSE-C, DSSE-KMS |
| **Lifecycle** | Transition to cheaper tiers automatically |
| **Performance** | 3,500 PUT/COPY/POST/DELETE, 5,500 GET/HEAD per prefix |

### S3 Storage Classes

| Class | Use Case | Durability | Cost |
|-------|----------|-----------|------|
| **Standard** | Frequently accessed data | 99.99% | Highest |
| **Intelligent-Tiering** | Unknown access patterns | 99.9% | Auto-optimized |
| **Standard-IA** | Infrequent access (< 30 days) | 99.9% | Medium |
| **One Zone-IA** | Non-critical, infrequent | 99.5% | Low-Medium |
| **Glacier** | Archive (retrieval in hours) | 99.99% | Very Low |
| **Deep Archive** | Long-term archive (12 hours retrieval) | 99.99% | Lowest |

### How S3 Works

```
Step 1: Create S3 bucket (globally unique name)
Step 2: Upload objects (files) to bucket
Step 3: Access via URL or API
Step 4: S3 stores across multiple data centers
Step 5: Download/retrieve objects on demand
Step 6: Optional: Lifecycle policies move to cheaper storage
Step 7: Optional: Versioning keeps previous versions
```

### S3 Code Examples

```python
import boto3
from botocore.exceptions import ClientError

s3_client = boto3.client('s3')
bucket_name = 'my-bucket-name'

# 1. Create Bucket
try:
    s3_client.create_bucket(
        Bucket=bucket_name,
        CreateBucketConfiguration={'LocationConstraint': 'us-east-1'}
    )
    print(f"Bucket {bucket_name} created")
except ClientError as e:
    print(f"Error: {e}")

# 2. Upload File (Put Object)
s3_client.upload_file(
    Filename='local-file.txt',
    Bucket=bucket_name,
    Key='uploads/file.txt'  # S3 path
)
print("File uploaded")

# 3. Download File (Get Object)
s3_client.download_file(
    Bucket=bucket_name,
    Key='uploads/file.txt',
    Filename='downloaded-file.txt'
)
print("File downloaded")

# 4. List Objects
response = s3_client.list_objects_v2(
    Bucket=bucket_name,
    Prefix='uploads/'
)
for obj in response.get('Contents', []):
    print(f"File: {obj['Key']}, Size: {obj['Size']} bytes")

# 5. Delete Object
s3_client.delete_object(
    Bucket=bucket_name,
    Key='uploads/file.txt'
)
print("File deleted")

# 6. Generate Pre-Signed URL (temporary access)
url = s3_client.generate_presigned_url(
    'get_object',
    Params={'Bucket': bucket_name, 'Key': 'uploads/file.txt'},
    ExpiresIn=3600  # 1 hour
)
print(f"Presigned URL: {url}")

# 7. Set Lifecycle Policy (auto-archive old files)
s3_client.put_bucket_lifecycle_configuration(
    Bucket=bucket_name,
    LifecycleConfiguration={
        'Rules': [
            {
                'Id': 'archive-old-files',
                'Status': 'Enabled',
                'Filter': {'Prefix': 'logs/'},
                'Transitions': [
                    {
                        'Days': 30,
                        'StorageClass': 'STANDARD_IA'
                    },
                    {
                        'Days': 90,
                        'StorageClass': 'GLACIER'
                    }
                ]
            }
        ]
    }
)
print("Lifecycle policy set")

# 8. Enable Versioning
s3_client.put_bucket_versioning(
    Bucket=bucket_name,
    VersioningConfiguration={'Status': 'Enabled'}
)

# 9. Enable Server-Side Encryption
s3_client.put_bucket_encryption(
    Bucket=bucket_name,
    ServerSideEncryptionConfiguration={
        'Rules': [
            {
                'ApplyServerSideEncryptionByDefault': {
                    'SSEAlgorithm': 'AES256'
                }
            }
        ]
    }
)

# 10. Multipart Upload (for large files)
from boto3.s3.transfer import TransferConfig

config = TransferConfig(multipart_threshold=1024*25, max_concurrency=10)
s3_client.upload_file(
    Filename='large-file.zip',
    Bucket=bucket_name,
    Key='uploads/large-file.zip',
    Config=config
)
```

### Use Cases for S3
✅ **Website hosting** (static files, assets)  
✅ **Data lake** (store raw data for analytics)  
✅ **Backup and archival** (long-term storage)  
✅ **Log storage** (application/access logs)  
✅ **Media storage** (images, videos, documents)  
✅ **Machine learning** (training data)  
✅ **Big data analytics** (data warehouse)  
✅ **Disaster recovery** (multi-region backup)  

---

## EFS (Elastic File System)

### What is EFS?
- **Network file system** for Linux EC2 instances
- Acts like a **traditional file system** mounted on servers
- **Shared storage** across multiple EC2 instances simultaneously
- **Automatic scaling** - grows as you add files
- **POSIX-compliant** file system (like NFS)
- Slower than EBS but shared and elastic

### Key Characteristics

| Feature | Details |
|---------|---------|
| **Storage Type** | File system (NFS-like) |
| **Access Pattern** | POSIX file system mounted on EC2 |
| **Scalability** | Auto-scaling (no pre-provisioning) |
| **Throughput** | Bursting/provisioned modes |
| **File Size** | Up to 500 TiB per file system |
| **Latency** | Lower than S3, higher than EBS |
| **Availability** | 99.99% |
| **Concurrent Access** | Multiple EC2 instances |
| **Cost** | Storage + throughput mode |
| **Security** | VPC security groups, encryption at rest |
| **Backup** | AWS Backup support |
| **Replication** | Can replicate across regions |

### How EFS Works

```
Step 1: Create EFS in VPC
Step 2: Mount targets in multiple availability zones
Step 3: EC2 instances mount EFS as NFS share
Step 4: Multiple instances access same files simultaneously
Step 5: Changes immediately visible to all instances
Step 6: Storage grows automatically
Step 7: Data persists even if instance terminates
```

### EFS Code Examples

```python
import boto3

efs_client = boto3.client('efs')
ec2 = boto3.resource('ec2')

# 1. Create File System
response = efs_client.create_file_system(
    PerformanceMode='generalPurpose',  # or 'maxIO'
    ThroughputMode='bursting',  # or 'provisioned'
    Encrypted=True,
    Tags=[
        {'Key': 'Name', 'Value': 'my-efs'},
        {'Key': 'Environment', 'Value': 'production'}
    ]
)
file_system_id = response['FileSystemId']
print(f"EFS created: {file_system_id}")

# 2. Create Mount Target (in each subnet/AZ)
vpc_id = 'vpc-xxxxx'
subnets = ec2.subnets.filter(Filters=[{'Name': 'vpc-id', 'Values': [vpc_id]}])

for subnet in subnets:
    response = efs_client.create_mount_target(
        FileSystemId=file_system_id,
        SubnetId=subnet.id,
        SecurityGroups=['sg-xxxxx']  # Security group allowing NFS (port 2049)
    )
    print(f"Mount target created in subnet {subnet.id}")

# 3. Create Access Point (optional, for application access)
response = efs_client.create_access_point(
    FileSystemId=file_system_id,
    PosixUserConfig={
        'Uid': 1000,
        'Gid': 1000
    },
    RootDirectory={
        'Path': '/data',
        'CreationInfo': {
            'OwnerUid': 1000,
            'OwnerGid': 1000,
            'Permissions': '755'
        }
    },
    Tags=[{'Key': 'Name', 'Value': 'app-access-point'}]
)
access_point_id = response['AccessPointId']
print(f"Access point created: {access_point_id}")
```

### EFS Mounting on EC2 (Bash Script)

```bash
#!/bin/bash

# 1. Install NFS client
sudo yum install -y nfs-utils

# 2. Create mount directory
sudo mkdir -p /mnt/efs

# 3. Mount EFS
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 \
  fs-xxxxx.efs.us-east-1.amazonaws.com:/ /mnt/efs

# 4. Test mount
ls -la /mnt/efs

# 5. Make persistent (add to /etc/fstab)
echo "fs-xxxxx.efs.us-east-1.amazonaws.com:/ /mnt/efs nfs4 defaults,_netdev 0 0" | sudo tee -a /etc/fstab

# 6. Use EFS like normal file system
touch /mnt/efs/test-file.txt
echo "Hello from EFS" > /mnt/efs/shared-data.txt
```

### Use Cases for EFS
✅ **Shared file storage** (multiple instances need same files)  
✅ **Content repositories** (web servers serving same content)  
✅ **Big data analysis** (parallel processing across instances)  
✅ **Machine learning** (shared training data)  
✅ **Home directories** (users across instances)  
✅ **Database backups** (centralized storage)  
✅ **Containerized apps** (Kubernetes persistent volumes)  

---

## Comparison Table

| Aspect | S3 | EFS |
|--------|-----|-----|
| **Type** | Object storage | Network file system |
| **Access** | HTTP/HTTPS API | NFS mount (POSIX) |
| **Shared Access** | Global (via API) | Multiple EC2 instances simultaneously |
| **Scalability** | Unlimited | Auto-scaling, no provisioning |
| **Latency** | Milliseconds (retrieval) | Lower latency than S3 |
| **Performance** | Request-based | Throughput-based |
| **Pricing** | Storage + requests | Storage + throughput |
| **Use Case** | Static files, archival, data lake | Shared file system, dynamic data |
| **Consistency** | Eventual | POSIX-compliant |
| **Availability** | 99.99% | 99.99% |
| **Regional** | Regional or Global | Regional (within VPC) |
| **Backup** | Versioning, lifecycle policies | AWS Backup, snapshots |
| **Mounted** | No | Yes, like traditional NFS |
| **Cost** | Cheaper for archival | Higher throughput cost |
| **Security** | IAM, bucket policies, ACLs | Security groups, IAM roles |

---

## When to Use What

### Use **S3** When:
1. ✅ Storing **static files** (images, videos, documents)
2. ✅ Building **data lakes** or **data warehouses**
3. ✅ **Archiving** data long-term
4. ✅ Hosting **static websites**
5. ✅ Storing **application logs**
6. ✅ Sharing **files globally** (CDN + S3)
7. ✅ Need **infinite scalability** without provisioning
8. ✅ Need **11 nines durability** (backup)
9. ✅ Different access patterns (frequent → archive lifecycle)
10. ✅ Multi-region **disaster recovery**

### Use **EFS** When:
1. ✅ Multiple **EC2 instances need shared access** to same files
2. ✅ Building **web server clusters** (content on EFS)
3. ✅ **Dynamic file updates** across instances
4. ✅ **Home directories** for users (NFS)
5. ✅ **Database files** shared across servers
6. ✅ Container orchestration (**Kubernetes persistent volumes**)
7. ✅ **High-performance** file access (lower latency)
8. ✅ POSIX-compliant file system **requirements**
9. ✅ **Real-time collaboration** on files
10. ✅ Need **ACID compliance** for file operations

---

## Real-World Scenarios

### Scenario 1: E-Commerce Website

```
Architecture:
┌─────────────────────────────────────────────┐
│           CloudFront CDN                     │
└─────────────┬───────────────────────────────┘
              │
              ↓
    ┌─────────────────────┐
    │  S3 (Origin)        │
    ├─────────────────────┤
    │ • Product images    │
    │ • Videos            │
    │ • PDFs              │
    │ • Static CSS/JS     │
    │ • Versioning ON     │
    └─────────────────────┘

S3 Features Used:
- CloudFront distribution for fast global delivery
- Versioning for product image updates
- Lifecycle: Archive old product images to Glacier after 1 year
- Pre-signed URLs for user-generated content uploads
- Server-side encryption for sensitive data

Cost Optimization:
- Standard storage for current products
- Intelligent-Tiering for seasonal products
- Deep Archive for historical data (invoices)
```

### Scenario 2: Multi-Instance Web Server Farm

```
Architecture:
┌──────────────────────────────────────────┐
│           Load Balancer                  │
└──────────┬───────────────────────────────┘
           │
    ┌──────┴─────┬─────────┐
    ↓            ↓         ↓
┌────────┐  ┌────────┐  ┌────────┐
│ EC2-1  │  │ EC2-2  │  │ EC2-3  │
└────────┘  └────────┘  └────────┘
    │            │         │
    └──────┬─────┴────┬────┘
           ↓
    ┌──────────────────┐
    │  EFS             │
    ├──────────────────┤
    │ /var/www/html    │ ← All instances share
    │ /home/users      │ ← User home dirs
    │ /data/uploads    │ ← User uploads
    └──────────────────┘

Benefits:
- All instances serve same website files
- User uploads immediately visible to all
- Centralized logging
- Easy scaling (add new instance, mount EFS)
```

### Scenario 3: Data Lake + Analytics

```
Architecture:
Step 1: Data Collection
  └─→ S3 (Raw Data)
      ├─ s3://data-lake/raw/2024/01/15/ ← Daily raw data
      ├─ s3://data-lake/raw/2024/01/16/
      └─ Versioning enabled

Step 2: Data Processing (Glue)
  └─→ S3 (Processed Data)
      ├─ s3://data-lake/processed/csv/
      └─ s3://data-lake/processed/parquet/

Step 3: Archival
  └─→ S3 Lifecycle Policy
      ├─ 30 days: STANDARD_IA
      ├─ 90 days: GLACIER
      └─ 365 days: DEEP_ARCHIVE

Cost Example (1 TB):
- Month 1-3 (Standard): $23.55
- Month 4-12 (Standard-IA): $12.80/month
- After 1 year (Glacier): $4/month
- After 1 year (Deep Archive): $1/month
```

### Scenario 4: Containerized App with Shared Storage

```
Kubernetes Cluster
┌───────────────────────────────────────┐
│        Worker Nodes (EC2)             │
├───────────────────────────────────────┤
│ ┌──────────┐  ┌──────────┐            │
│ │ Pod 1    │  │ Pod 2    │ ...        │
│ │ (Replica)│  │ (Replica)│            │
│ └──────────┘  └──────────┘            │
│      │              │                 │
│      └──────┬───────┘                 │
│             ↓                         │
│      ┌─────────────────┐              │
│      │ PersistentVolume│              │
│      │ (EFS Mount)     │              │
│      │ /data/           │              │
│      └─────────────────┘              │
└───────────────────────────────────────┘
            ↓
     ┌─────────────┐
     │    EFS      │
     │  Regional   │
     └─────────────┘

Use Case:
- All Pod replicas share /data
- Database files centralized
- Logs aggregated
- Easy pod rescheduling
```

---

## Interview Q&A

### Q1: When would you use S3 over EFS?
**A**: Use S3 when you need **static files, unlimited scalability, or archival**. EFS is for **shared dynamic file access** across EC2 instances. Example: Use S3 for website images/CSS, use EFS for shared log files.

### Q2: Can I mount S3 like EFS?
**A**: Not directly, but you can use **S3 FUSE** or **s3fs** to mount S3 like a file system. However, it's not recommended for production - it's slow and adds latency.

### Q3: Is EFS replicated across regions?
**A**: No, EFS is **regional only** (across AZs within a region). For multi-region, use **S3 cross-region replication** or manually replicate EFS data to another region's EFS.

### Q4: What's the cost difference?
**A**: 
- S3 Standard: $0.023/GB/month
- S3 Glacier: $0.004/GB/month
- EFS: $0.30/GB/month (Standard)
- EFS is ~10x more expensive than S3 Standard

### Q5: Can multiple EC2 instances access the same EFS?
**A**: Yes, that's the whole point! Multiple instances in **same VPC/region** can mount and access EFS simultaneously.

### Q6: What happens when EFS fills up?
**A**: EFS **automatically scales**. There's no "full" - it just keeps growing as you add files (up to 500 TiB).

### Q7: How do I backup S3?
**A**: 
- **Versioning** - Keep previous versions
- **Lifecycle policies** - Move to Glacier
- **Cross-region replication** - Automatic sync to another region
- **AWS Backup** - Centralized backup service

### Q8: Can I delete files from EFS?
**A**: Yes, delete operations work like normal file systems. Use `rm` command or boto3 `delete_object()`.

### Q9: EFS vs EBS for EC2 storage?
**A**: 
- **EBS** - Block storage (like hard drive), attached to ONE instance
- **EFS** - File storage, shared across multiple instances
- Use EFS when you need **sharing**, use EBS for **single instance**

### Q10: How do I access S3 from EC2?
**A**: Use **IAM role** on EC2 with S3 permissions. Then boto3/AWS CLI works without credentials.

---

## Decision Flow Chart

```
START: Which AWS storage?
│
├─ Do you need shared file access across multiple EC2s?
│  ├─ YES → EFS ✓
│  └─ NO → Continue
│
├─ Do you need object/file storage (not live database)?
│  ├─ YES → S3 ✓
│  └─ NO → Consider EBS or database
│
├─ Is this for archival/backup?
│  └─ YES → S3 with Lifecycle → Glacier ✓
│
├─ Do you need a traditional file system?
│  ├─ YES → EFS ✓
│  └─ NO → S3
│
└─ Do you need instant access speed?
   ├─ EFS faster (lower latency than S3)
   └─ S3 slower (milliseconds for retrieval)
```

---

## Key Takeaways

1. **S3** = Object storage, static files, archival, infinite scale
2. **EFS** = Network file system, shared across instances, POSIX-compliant
3. **For static websites** → S3 + CloudFront
4. **For shared instance storage** → EFS
5. **For archival** → S3 + Lifecycle policies
6. **For databases** → EBS (single instance) or EFS (shared)
