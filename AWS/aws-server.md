# AWS Compute Services: EC2 and IAM

## Table of Contents
1. [EC2 (Elastic Compute Cloud)](#ec2)
2. [IAM (Identity and Access Management)](#iam)
3. [EC2 vs Other Compute Options](#ec2-vs-alternatives)
4. [When to Use What](#when-to-use)
5. [Real-World Scenarios](#real-world-scenarios)

---

## EC2 (Elastic Compute Cloud)

### What is EC2?
- **Virtual servers** in the cloud (on-demand computing)
- Provides **complete control** over OS, software, configuration
- Pay for compute time you use
- Can scale up/down based on demand
- Runs any application (web servers, databases, app servers)
- Multiple instance types for different workloads

### Key Characteristics

| Feature | Details |
|---------|---------|
| **Type** | Virtual Machines (IaaS) |
| **OS Support** | Linux, Windows, Mac |
| **Instance Types** | General, Compute, Memory, Storage, GPU optimized |
| **Scaling** | Manual or Auto Scaling Groups |
| **Storage** | EBS (attached block storage), Instance store (ephemeral) |
| **Pricing** | On-Demand, Reserved, Spot, Dedicated Hosts |
| **Networking** | VPC, subnets, security groups, elastic IPs |
| **Launching** | AMI (Amazon Machine Images) |
| **Load Balancing** | Application/Network/Classic Load Balancer |
| **Monitoring** | CloudWatch metrics |
| **Cost** | $0.0116/hour (t3.micro) to $100+/hour (GPU instances) |

### EC2 Instance Types

| Type | Use Case | Example | vCPU | Memory |
|------|----------|---------|------|--------|
| **t3.micro** | Low traffic, testing, free tier | Web server | 1 | 1 GB |
| **t3.small** | Burst workloads | Small web app | 2 | 2 GB |
| **m5.large** | General purpose | Web/app server | 2 | 8 GB |
| **m5.2xlarge** | High traffic | Large application | 8 | 32 GB |
| **c5.large** | Compute optimized | Processing, CI/CD | 2 | 4 GB |
| **r5.large** | Memory optimized | In-memory DB, cache | 2 | 16 GB |
| **g4dn.xlarge** | GPU workload | ML, rendering | 4 vCPU + GPU | 16 GB |
| **i3.large** | Storage optimized | Big data, NoSQL | 2 | 15.25 GB |

### EC2 Pricing Models

| Model | Best For | Cost |
|-------|----------|------|
| **On-Demand** | Flexible, unpredictable | Full hourly rate |
| **Reserved** | Long-term (1-3 years) | 30-70% discount |
| **Spot** | Fault-tolerant, interruptions OK | 90% discount |
| **Savings Plans** | Consistent usage | 20-40% discount |
| **Dedicated Hosts** | License compliance | Hourly billing |

### How EC2 Works

```
Step 1: Choose AMI (base image)
Step 2: Select instance type (CPU, memory, network)
Step 3: Configure networking (VPC, subnet, security groups)
Step 4: Add storage (EBS volumes)
Step 5: Add IAM role (permissions)
Step 6: Launch instance
Step 7: Connect via SSH/RDP
Step 8: Install software and configure
Step 9: Allocate Elastic IP (fixed public IP)
Step 10: Add to Load Balancer if needed
```

### EC2 Code Examples

```python
import boto3

ec2_client = boto3.client('ec2')
ec2_resource = boto3.resource('ec2')

# 1. Launch Instance
instances = ec2_resource.create_instances(
    ImageId='ami-0c55b159cbfafe1f0',  # Amazon Linux 2
    MinCount=1,
    MaxCount=1,
    InstanceType='t3.micro',
    KeyName='my-keypair',  # For SSH access
    SecurityGroupIds=['sg-xxxxx'],
    IamInstanceProfile={'Name': 'EC2-Instance-Role'},
    TagSpecifications=[
        {
            'ResourceType': 'instance',
            'Tags': [
                {'Key': 'Name', 'Value': 'web-server-1'},
                {'Key': 'Environment', 'Value': 'production'}
            ]
        }
    ],
    BlockDeviceMappings=[
        {
            'DeviceName': '/dev/xvda',
            'Ebs': {
                'VolumeSize': 20,
                'VolumeType': 'gp3',
                'DeleteOnTermination': True,
                'Encrypted': True
            }
        }
    ]
)
instance_id = instances[0].id
print(f"Instance launched: {instance_id}")

# 2. Start Instance
ec2_client.start_instances(InstanceIds=[instance_id])

# 3. Stop Instance (still charged for EBS)
ec2_client.stop_instances(InstanceIds=[instance_id])

# 4. Reboot Instance
ec2_client.reboot_instances(InstanceIds=[instance_id])

# 5. Allocate Elastic IP
allocation = ec2_client.allocate_address(Domain='vpc')
elastic_ip = allocation['PublicIp']
ec2_client.associate_address(
    InstanceId=instance_id,
    AllocationId=allocation['AllocationId']
)
print(f"Elastic IP assigned: {elastic_ip}")

# 6. Describe Instances
response = ec2_client.describe_instances(InstanceIds=[instance_id])
for reservation in response['Reservations']:
    for instance in reservation['Instances']:
        print(f"State: {instance['State']['Name']}")
        print(f"Public IP: {instance.get('PublicIpAddress')}")
        print(f"Private IP: {instance['PrivateIpAddress']}")

# 7. Create Auto Scaling Group
autoscaling = boto3.client('autoscaling')
autoscaling.create_launch_template(
    LaunchTemplateName='web-server-template',
    LaunchTemplateData={
        'ImageId': 'ami-0c55b159cbfafe1f0',
        'InstanceType': 't3.micro',
        'KeyName': 'my-keypair',
        'SecurityGroupIds': ['sg-xxxxx']
    }
)

autoscaling.create_auto_scaling_group(
    AutoScalingGroupName='web-server-asg',
    LaunchTemplate={
        'LaunchTemplateName': 'web-server-template',
        'Version': '$Latest'
    },
    MinSize=2,
    MaxSize=10,
    DesiredCapacity=3,
    VPCZoneIdentifier='subnet-xxxxx,subnet-yyyyy',
    TargetGroupARNs=['arn:aws:elasticloadbalancing:...']
)

# 8. Add Scaling Policy (scale on CPU)
autoscaling.put_scaling_policy(
    AdjustmentType='ChangeInCapacity',
    AutoScalingGroupName='web-server-asg',
    PolicyName='cpu-scale-up',
    ScalingAdjustment=2  # Add 2 instances
)

# 9. Terminate Instance
ec2_client.terminate_instances(InstanceIds=[instance_id])
```

### EC2 User Data Script

```bash
#!/bin/bash
# This runs when instance starts

# Update system
yum update -y

# Install Apache
yum install -y httpd

# Start Apache
systemctl start httpd
systemctl enable httpd

# Create web page
echo "<h1>Hello from $(hostname -f)</h1>" > /var/www/html/index.html

# Install CloudWatch agent
wget https://s3.amazonaws.com/amazoncloudwatch-agent/amazon_linux/amd64/latest/amazon-cloudwatch-agent.rpm
rpm -U ./amazon-cloudwatch-agent.rpm

# Log setup completion
echo "Setup complete" > /var/log/setup.log
```

### Use Cases for EC2
✅ **Web servers** (Apache, Nginx)  
✅ **Application servers** (Node.js, Python, Java)  
✅ **Databases** (MySQL, PostgreSQL, MongoDB)  
✅ **Machine learning** (GPU instances for training)  
✅ **Batch processing** (data transformation jobs)  
✅ **Development environments** (testing, staging)  
✅ **CI/CD pipelines** (Jenkins, GitLab Runner)  
✅ **Desktop applications** (Windows EC2)  

---

## IAM (Identity and Access Management)

### What is IAM?
- **Access control service** for AWS resources
- Manages **users, groups, roles, policies**
- **Principle of least privilege** - give minimum needed permissions
- **No cost** - part of AWS account
- **Global service** (not region-specific)
- Enables **federated access** and **SSO**

### Key Components

| Component | Purpose | Example |
|-----------|---------|---------|
| **Users** | Individual people or applications | john@company.com, CI/CD bot |
| **Groups** | Collection of users | Developers, DevOps, Finance |
| **Roles** | Set of permissions for AWS service | EC2-Instance-Role |
| **Policies** | JSON permissions document | S3ReadOnly, AdminAccess |
| **Credentials** | Access key ID + Secret key | For programmatic access |
| **MFA** | Multi-factor authentication | One-time code on mobile |

### IAM Policy Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadS3Buckets",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    },
    {
      "Sid": "DenyDeleteBucket",
      "Effect": "Deny",
      "Action": "s3:DeleteBucket",
      "Resource": "arn:aws:s3:::my-bucket"
    }
  ]
}
```

### How IAM Works

```
Step 1: Create IAM users or assume roles
Step 2: Create policies (JSON permission documents)
Step 3: Attach policies to users/groups/roles
Step 4: User makes API request with credentials
Step 5: IAM checks permissions
Step 6: Access granted or denied
```

### IAM Code Examples

```python
import boto3

iam_client = boto3.client('iam')

# 1. Create IAM User
iam_client.create_user(
    UserName='john.doe',
    Tags=[
        {'Key': 'Department', 'Value': 'Engineering'},
        {'Key': 'Environment', 'Value': 'Production'}
    ]
)

# 2. Create Access Key (for programmatic access)
response = iam_client.create_access_key(UserName='john.doe')
access_key_id = response['AccessKey']['AccessKeyId']
secret_access_key = response['AccessKey']['SecretAccessKey']
print(f"Access Key: {access_key_id}")
print(f"Secret Key: {secret_access_key}")  # Store securely!

# 3. Create Group
iam_client.create_group(GroupName='Developers')

# 4. Add User to Group
iam_client.add_user_to_group(
    GroupName='Developers',
    UserName='john.doe'
)

# 5. Create and Attach Policy
policy_document = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::dev-bucket",
                "arn:aws:s3:::dev-bucket/*"
            ]
        }
    ]
}

iam_client.put_group_policy(
    GroupName='Developers',
    PolicyName='S3AccessPolicy',
    PolicyDocument=json.dumps(policy_document)
)

# 6. Create Role (for AWS services)
assume_role_policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "ec2.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}

response = iam_client.create_role(
    RoleName='EC2-S3-Access-Role',
    AssumeRolePolicyDocument=json.dumps(assume_role_policy),
    Description='EC2 instances can read from S3'
)
role_arn = response['Role']['Arn']

# 7. Attach Policy to Role
iam_client.attach_role_policy(
    RoleName='EC2-S3-Access-Role',
    PolicyArn='arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess'
)

# 8. Create Instance Profile (for EC2)
iam_client.create_instance_profile(
    InstanceProfileName='EC2-Instance-Profile'
)
iam_client.add_role_to_instance_profile(
    InstanceProfileName='EC2-Instance-Profile',
    RoleName='EC2-S3-Access-Role'
)

# 9. Enable MFA for User
iam_client.enable_mfa_device(
    UserName='john.doe',
    SerialNumber='arn:aws:iam::123456789012:mfa/john-mfa-device',
    AuthenticationCode1='123456',  # From MFA device
    AuthenticationCode2='789012'
)

# 10. List IAM Users
response = iam_client.list_users()
for user in response['Users']:
    print(f"User: {user['UserName']}, Created: {user['CreateDate']}")

# 11. Get User Access Keys
response = iam_client.list_access_keys(UserName='john.doe')
for key in response['AccessKeyMetadata']:
    print(f"Key ID: {key['AccessKeyId']}, Status: {key['Status']}")

# 12. Delete Access Key (key rotation)
iam_client.delete_access_key(
    UserName='john.doe',
    AccessKeyId='AKIAIOSFODNN7EXAMPLE'
)

# 13. Create Policy for EC2 Auto Scaling
asg_policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "autoscaling:*",
                "ec2:*",
                "elasticloadbalancing:*"
            ],
            "Resource": "*"
        }
    ]
}

iam_client.put_user_policy(
    UserName='devops.user',
    PolicyName='AutoScalingPolicy',
    PolicyDocument=json.dumps(asg_policy)
)
```

### IAM Best Practices

```
1. ✅ Enable MFA for all users
2. ✅ Use temporary credentials (roles) instead of long-term keys
3. ✅ Apply principle of least privilege
4. ✅ Rotate access keys every 90 days
5. ✅ Use groups for managing permissions
6. ✅ Enable CloudTrail to audit IAM actions
7. ✅ Use service roles for EC2/Lambda/RDS
8. ✅ Never use root account for daily work
9. ✅ Use Secrets Manager for storing secrets
10. ✅ Implement password policies
```

### Use Cases for IAM
✅ **User access control** (developers, ops, finance)  
✅ **EC2 instance permissions** (S3 access without keys)  
✅ **Lambda execution roles** (permissions to services)  
✅ **Cross-account access** (multi-account organizations)  
✅ **Federated access** (SSO, LDAP, SAML)  
✅ **API key management** (programmatic access)  
✅ **Audit and compliance** (CloudTrail integration)  

---

## EC2 vs Other Compute Options

| Aspect | EC2 | Lambda | ECS/Fargate | App Runner |
|--------|-----|--------|-----------|-----------|
| **Type** | Virtual Machines | Serverless | Container | Managed Container |
| **Management** | Full control | No servers | Partial | Minimal |
| **Scaling** | Manual / ASG | Automatic | Auto scaling | Automatic |
| **Cost** | Always running | Per execution | Container time | Application time |
| **Languages** | Any (full OS) | Limited (Node, Python, Go, Java, .NET) | Any (Docker) | Any (Docker) |
| **Storage** | EBS, instance store | /tmp (512MB) | EBS, EFS | Limited |
| **Startup Time** | Minutes | <1 second | Seconds | Seconds |
| **Best For** | Full applications | Event-driven | Microservices | Web apps |

---

## When to Use What

### Use **EC2** When:
1. ✅ Need **full OS control** (Linux, Windows, Mac)
2. ✅ Running **long-running applications** (24/7)
3. ✅ Need **persistent storage** with high performance
4. ✅ Running **stateful applications** (databases, caches)
5. ✅ Need **custom networking** (VPC, security groups)
6. ✅ Running **legacy applications**
7. ✅ Need **GPU computing** (ML training, rendering)
8. ✅ Building **web servers, app servers**

### Use **IAM** For:
1. ✅ **User management** - controlling who has access
2. ✅ **Service roles** - EC2, Lambda, RDS getting permissions
3. ✅ **Least privilege** - restrict permissions to minimum needed
4. ✅ **Audit trail** - CloudTrail tracks IAM changes
5. ✅ **Multi-account** - cross-account access
6. ✅ **Federation** - SSO, corporate LDAP

---

## Real-World Scenarios

### Scenario 1: Three-Tier Web Application

```
Architecture:
┌──────────────────────────────────────────────┐
│         Internet / CloudFront                │
└──────────────────┬───────────────────────────┘
                   ↓
        ┌──────────────────────┐
        │  Application Load    │
        │  Balancer            │
        └──────────────────────┘
                   ↓
        ┌──────────────────────┐
        │  EC2 Web Tier        │
        ├──────────────────────┤
        │ • t3.medium x 3      │
        │ • Auto Scaling Group │
        │ • Nginx web servers  │
        │ • Min: 2, Max: 10    │
        └──────────────────────┘
                   ↓
        ┌──────────────────────┐
        │  EC2 App Tier        │
        ├──────────────────────┤
        │ • m5.large x 3       │
        │ • Node.js servers    │
        │ • Business logic     │
        │ • IAM Role (RDS)     │
        └──────────────────────┘
                   ↓
        ┌──────────────────────┐
        │  RDS Database        │
        │  (See DB file)       │
        └──────────────────────┘

IAM Roles:
1. WebTierRole
   - Permissions: ECR (pull images), CloudWatch (logs)
   
2. AppTierRole
   - Permissions: RDS (database), S3 (uploads), Secrets Manager
   
3. EC2AdminRole
   - Permissions: EC2 management, ASG control
```

### Scenario 2: Auto Scaling Web Server Farm

```
Architecture:
         Traffic Spikes
              ↓
    Load: 500 req/sec
              ↓
    ┌────────────────────┐
    │ CloudWatch Metric  │
    │ (CPU > 70%)        │
    └────────────────────┘
              ↓
    ┌────────────────────┐
    │ Scaling Policy     │
    │ (Add 2 instances)  │
    └────────────────────┘
              ↓
    ┌────────────────────┐
    │  ASG Creates 2x    │
    │  New EC2 Instances │
    │  from AMI          │
    └────────────────────┘
              ↓
    Instances Boot
    └─ User Data: Install Apache
    └─ Attach IAM Role (permissions)
    └─ Register with Load Balancer
              ↓
    Now handling more traffic!

Configuration:
- Min: 2, Max: 20, Desired: 5
- Scale up: CPU > 70%
- Scale down: CPU < 30%
- Cooldown: 5 minutes
```

### Scenario 3: IAM Multi-Team Structure

```
AWS Account Structure:
┌──────────────────────────────────────────┐
│  Root Account                             │
│  (Only for AWS account management)        │
└──────────────────────────────────────────┘
         │
         ├─→ Group: Developers
         │   ├─ User: alice, bob, charlie
         │   └─ Policy: EC2Full, S3Dev, RDSDev
         │
         ├─→ Group: DevOps
         │   ├─ User: dave, emma
         │   └─ Policy: EC2Admin, IAM, VPC
         │
         ├─→ Group: Finance
         │   ├─ User: frank, grace
         │   └─ Policy: BillingRead (read-only)
         │
         └─→ Role: Lambda-Execution
             └─ Policy: DynamoDB, S3, CloudWatch

Access Pattern:
john.developer (DevTeam)
  ├─ Create EC2 instances ✓
  ├─ Delete RDS database ✗ (no permission)
  ├─ View billing ✗ (no permission)
  └─ Access dev-bucket S3 ✓
```

### Scenario 4: Cross-Account Access

```
Company Structure: HQ + 3 Subsidiaries

HQ AWS Account (Master)
├─ IAM Users
├─ Billing Management
└─ Master Roles

Subsidiary A Account
├─ Production infrastructure
├─ Assume: "CrossAccountRole" from HQ
└─ HQ users can manage with MFA

Subsidiary B Account
├─ Development infrastructure
└─ Same cross-account access

Subsidiary C Account
├─ Testing infrastructure
└─ Same cross-account access

Benefits:
- Separate accounts for isolation
- HQ can manage across accounts
- Easy to audit who accessed what
- Subsidiary can revoke access anytime
```

---

## Interview Q&A

### Q1: What's the difference between EC2 and Lambda?
**A**: EC2 is a **virtual machine you manage completely** - good for long-running apps, full OS control. Lambda is **serverless** - runs code on demand, scales automatically, pay per execution. Use EC2 for 24/7 apps, Lambda for event-driven tasks.

### Q2: How do I give EC2 access to S3 without credentials?
**A**: Create an **IAM role** with S3 permissions, then attach it to EC2 as an **instance profile**. EC2 automatically gets temporary credentials from the role.

### Q3: What's the difference between a user and a role?
**A**: **User** is for a person/application with long-term credentials. **Role** is for temporary access by AWS services (EC2, Lambda) with auto-rotating credentials.

### Q4: How do I rotate IAM access keys?
**A**: Create new access key, update code to use it, delete old key. This should be done every 90 days for security.

### Q5: Can I use EC2 and Kubernetes together?
**A**: Yes! **EKS (Elastic Kubernetes Service)** runs Kubernetes on EC2. Kubernetes manages containers, EC2 provides the underlying compute.

### Q6: What's the cheapest way to run always-on EC2?
**A**: **Reserved instances** for 1-3 years give 30-70% discount. For 3-year commit: ~$0.003/hour (vs $0.0116 on-demand).

### Q7: How do I secure EC2 instances?
**A**: 
- Use security groups (firewall)
- Disable SSH from public internet
- Use key pairs (not passwords)
- Enable VPC encryption
- Regular patching and updates
- Use Secrets Manager for passwords

### Q8: What's an IAM policy?
**A**: A **JSON document** that specifies which AWS actions are allowed/denied on which resources. Example: Allow S3 GetObject on arn:aws:s3:::my-bucket/*.

### Q9: How many EC2 instances can I run?
**A**: **Default limit is 20** on-demand instances per region. You can request increases to AWS. No limit on spot instances (but they can be interrupted).

### Q10: What happens if I lose my key pair?
**A**: You're locked out! No way to SSH in. Solution: Create AMI from running instance, launch new instance from AMI with new key pair, or use Systems Manager Session Manager.

---

## Decision Flow Chart

```
START: Need to run compute?
│
├─ Do you need full OS control and 24/7 running?
│  ├─ YES → EC2 ✓
│  └─ NO → Continue
│
├─ Is this event-driven and short-lived (< 15min)?
│  ├─ YES → Lambda ✓
│  └─ NO → Reconsider EC2
│
├─ Do you need to control permissions?
│  └─ Use IAM ✓
│
├─ Is this a microservice or containerized?
│  ├─ YES → ECS/Fargate ✓
│  └─ NO → EC2 for full control
│
└─ Need scaling?
   ├─ Manual: Adjust EC2 count
   ├─ Automatic: Use Auto Scaling Groups
   └─ Serverless: Lambda (automatic)
```

---

## Key Takeaways

1. **EC2** = Full control over servers, for running 24/7 applications
2. **IAM** = Control who accesses what, principle of least privilege
3. **EC2 + IAM** = EC2 gets permissions through roles
4. **Auto Scaling** = Automatically add/remove EC2 as traffic changes
5. **Security** = Never use root account, always use MFA
