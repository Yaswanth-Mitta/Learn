# AWS Messaging Services: SQS vs SNS vs EventBridge

## Table of Contents
1. [SQS (Simple Queue Service)](#sqs)
2. [SNS (Simple Notification Service)](#sns)
3. [EventBridge](#eventbridge)
4. [Comparison Table](#comparison)
5. [When to Use What](#when-to-use)
6. [Real-World Examples](#real-world-examples)

---

## SQS (Simple Queue Service)

### What is SQS?
- **Queue-based messaging service** for asynchronous communication
- Messages are stored in a queue and processed by consumers
- **One producer → One consumer** (point-to-point messaging)
- Messages must be explicitly polled and deleted

### Key Characteristics

| Feature | Details |
|---------|---------|
| **Architecture** | Poll-based (consumers pull messages) |
| **Message Flow** | Producer → Queue → Consumer |
| **Delivery Model** | Point-to-point (one queue, one consumer processes) |
| **Message Retention** | 1 minute to 14 days (default: 4 days) |
| **Visibility Timeout** | 0 seconds to 12 hours (default: 30 seconds) |
| **Message Size** | Up to 256 KB (or 2 GB with Extended Client Library) |
| **Ordering** | FIFO queues (exactly-once, in-order) or Standard (best effort) |
| **Scaling** | Automatic - handles thousands of messages/second |

### How SQS Works

```
Step 1: Producer sends message → SQS Queue
Step 2: Message sits in queue until consumer polls
Step 3: Consumer receives message
Step 4: Consumer processes message
Step 5: Consumer sends DeleteMessage request
Step 6: Message removed from queue (if acknowledged)

If Step 5 fails (no acknowledgment), message becomes visible again after VisibilityTimeout
```

### SQS Code Example

```python
import boto3

client = boto3.client('sqs')
queue_url = 'https://sqs.us-east-1.amazonaws.com/123456789/my-queue'

# Producer: Send Message
response = client.send_message(
    QueueUrl=queue_url,
    MessageBody='Hello from SQS!'
)
print(f"Message ID: {response['MessageId']}")

# Consumer: Receive Message
response = client.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20  # Long polling
)

for message in response.get('Messages', []):
    print(f"Received: {message['Body']}")
    
    # Process the message
    # ... do something ...
    
    # Delete message after successful processing
    client.delete_message(
        QueueUrl=queue_url,
        ReceiptHandle=message['ReceiptHandle']
    )
```

### Use Cases for SQS
✅ Decoupling microservices  
✅ Buffering requests during traffic spikes  
✅ Batch processing jobs  
✅ Guaranteed message delivery with retry logic  
✅ Rate limiting and throttling  

---

## SNS (Simple Notification Service)

### What is SNS?
- **Publish-Subscribe messaging service**
- Sends messages to multiple subscribers **at once**
- **One producer → Many consumers** (pub-sub messaging)
- Push-based (sends immediately to all subscribers)
- No persistent storage (message lost if no subscriber available)

### Key Characteristics

| Feature | Details |
|---------|---------|
| **Architecture** | Push-based (messages sent immediately) |
| **Message Flow** | Producer → SNS Topic → Multiple Subscribers |
| **Delivery Model** | Publish-Subscribe (one topic, many subscribers) |
| **Message Retention** | Not stored (immediately delivered or lost) |
| **Message Size** | Up to 256 KB |
| **Ordering** | Best-effort (no guaranteed order) |
| **Subscribers** | SQS, Lambda, HTTP(S), Email, SMS, Application endpoints |
| **Scaling** | Automatic - millions of messages/second |

### How SNS Works

```
Step 1: Producer Publishes message to SNS Topic
Step 2: SNS immediately sends message to ALL subscribed endpoints
Step 3: Each subscriber receives message independently
Step 4: No guaranteed delivery if subscriber is offline

If subscriber is offline/not configured:
- Message is LOST (no retry, no queue)
- Only with SQS dead-letter queue can you catch failures
```

### SNS Code Example

```python
import boto3
import json

client = boto3.client('sns')
topic_arn = 'arn:aws:sns:us-east-1:123456789:my-topic'

# Publisher: Publish Message
response = client.publish(
    TopicArn=topic_arn,
    Message='Breaking news: Important update!',
    Subject='Alert',
    MessageStructure='json',  # For different messages per protocol
)
print(f"Message ID: {response['MessageId']}")

# Subscriber 1: Email
client.subscribe(
    TopicArn=topic_arn,
    Protocol='email',
    Endpoint='user@example.com'
)

# Subscriber 2: SQS Queue
client.subscribe(
    TopicArn=topic_arn,
    Protocol='sqs',
    Endpoint='arn:aws:sqs:us-east-1:123456789:my-queue'
)

# Subscriber 3: Lambda Function
client.subscribe(
    TopicArn=topic_arn,
    Protocol='lambda',
    Endpoint='arn:aws:lambda:us-east-1:123456789:function:my-function'
)
```

### Use Cases for SNS
✅ Fan-out pattern (one message → many consumers)  
✅ Sending notifications (email, SMS, push notifications)  
✅ Broadcasting system events  
✅ Mobile push notifications  
✅ Alert and monitoring notifications  

---

## EventBridge

### What is EventBridge?
- **Advanced event router and event bus service**
- Routes events from AWS services, apps, and SaaS to targets
- More sophisticated than SNS (rules, filtering, transformation)
- Serverless event processor
- **One-to-many routing with intelligent filtering**

### Key Characteristics

| Feature | Details |
|---------|---------|
| **Architecture** | Event-driven with routing rules |
| **Message Flow** | Event Source → Event Bus → Rules → Targets |
| **Delivery Model** | Event routing (one event bus, many targets) |
| **Message Retention** | Default rule matches all events; can filter |
| **Message Size** | Up to 10 MB |
| **Ordering** | Best-effort (can guarantee order per resource) |
| **Targets** | Lambda, SQS, SNS, Kinesis, API Gateway, EC2, ECS, etc. |
| **Features** | Event filtering, transformation, dead-letter queues, replay |
| **Sources** | AWS services, custom apps, SaaS integrations |

### Key Features
- **Rules & Filtering**: Route events based on patterns and conditions
- **Event Transformation**: Transform event payloads before delivery
- **Replay**: Replay events from a specific time
- **Cross-Account Events**: Route events between AWS accounts
- **Schema Registry**: Define and validate event schemas
- **Archives**: Store events for later replay
- **Dead-Letter Queues**: Handle failed deliveries

### How EventBridge Works

```
Step 1: Event source sends event to Event Bus
Step 2: Event Bus evaluates event against all rules
Step 3: Matched rules determine which targets receive event
Step 4: Event is optionally transformed
Step 5: Event sent to target (Lambda, SQS, etc.)
Step 6: If delivery fails, goes to DLQ for retry

EventBridge can filter and transform BEFORE sending to targets
```

### EventBridge Code Example

```python
import boto3
import json

client = boto3.client('events')

# 1. Create Event Bus
event_bus_name = 'my-event-bus'
# (default: 'default' event bus)

# 2. Put an Event
response = client.put_events(
    Entries=[
        {
            'Source': 'my.app',
            'DetailType': 'User Signup',
            'Detail': json.dumps({
                'userId': '12345',
                'email': 'user@example.com',
                'timestamp': '2024-01-15T10:30:00Z'
            }),
            'EventBusName': event_bus_name
        }
    ]
)

# 3. Create Rule with Filtering
client.put_rule(
    Name='process-user-signups',
    EventBusName=event_bus_name,
    EventPattern=json.dumps({
        'source': ['my.app'],
        'detail-type': ['User Signup'],
        'detail': {
            'email': [{'suffix': '@company.com'}]  # Filter by company email
        }
    }),
    State='ENABLED',
    Description='Process signups from company domain'
)

# 4. Add Targets to Rule
client.put_targets(
    Rule='process-user-signups',
    EventBusName=event_bus_name,
    Targets=[
        {
            'Id': '1',
            'Arn': 'arn:aws:lambda:us-east-1:123456789:function:process-signup',
            'RoleArn': 'arn:aws:iam::123456789:role/service-role',
            'DeadLetterConfig': {
                'Arn': 'arn:aws:sqs:us-east-1:123456789:dlq'
            }
        },
        {
            'Id': '2',
            'Arn': 'arn:aws:sqs:us-east-1:123456789:notification-queue',
            'RoleArn': 'arn:aws:iam::123456789:role/service-role'
        }
    ]
)

# 5. Transform Event Before Sending (Optional)
client.put_targets(
    Rule='process-user-signups',
    EventBusName=event_bus_name,
    Targets=[
        {
            'Id': '3',
            'Arn': 'arn:aws:sqs:us-east-1:123456789:transformed-queue',
            'RoleArn': 'arn:aws:iam::123456789:role/service-role',
            'InputTransformer': {
                'InputPathsMap': {
                    'userId': '$.detail.userId',
                    'email': '$.detail.email'
                },
                'InputTemplate': '{"processed_user": "<userId>", "contact": "<email>"}'
            }
        }
    ]
)
```

### Use Cases for EventBridge
✅ Complex event routing with filtering  
✅ Event transformation and enrichment  
✅ Multi-step workflows triggered by events  
✅ Cross-account event routing  
✅ SaaS integrations (Zendesk, Datadog, etc.)  
✅ Event replay and archival  
✅ Microservice orchestration  

---

## Comparison Table

| Aspect | SQS | SNS | EventBridge |
|--------|-----|-----|------------|
| **Pattern** | Point-to-Point | Pub-Sub | Event Router |
| **Delivery Model** | Pull (poll) | Push (immediate) | Push (event-driven) |
| **Primary Use** | Queuing & buffering | Broadcasting | Event routing & filtering |
| **Message Persistence** | Yes (1min-14days) | No | No |
| **Subscribers** | 1 queue, many consumers | Many subscribers | Many targets |
| **Ordering Guarantee** | FIFO queues available | No | Best-effort per resource |
| **Message Size** | 256 KB (256 MB with lib) | 256 KB | 10 MB |
| **Filtering** | Manual by consumer | No | Yes (rules-based) |
| **Transformation** | Manual by consumer | No | Yes (built-in) |
| **Cost** | Per request | Per notification | Per event + rules |
| **Best For** | Decoupling services | Notifications | Complex workflows |
| **Retry Logic** | Configurable | SNS+SQS combo | Built-in DLQ |
| **Schema Support** | No | No | Yes (Schema Registry) |
| **Event Replay** | No | No | Yes |

---

## When to Use What

### Use **SQS** When:
1. ✅ You need **guaranteed message delivery** and processing
2. ✅ You want to **decouple** services with buffering
3. ✅ Consumers can handle **variable load** (they poll as needed)
4. ✅ You need **message retention** and retry logic
5. ✅ Each message should be processed by **only one consumer**
6. ✅ You need **ordering guarantee** (use FIFO SQS)
7. ✅ You want **visibility timeout** for processing windows

**Example**: E-commerce order processing
- Order placed → SQS Queue
- Multiple workers poll and process orders
- Failed orders retry automatically

### Use **SNS** When:
1. ✅ You need **instant notification** to multiple parties
2. ✅ You want a **simple fan-out** pattern
3. ✅ Message is meant for **many subscribers** (email, SMS, push)
4. ✅ You don't need **message persistence**
5. ✅ Subscribers can handle **push notifications**
6. ✅ You want **low latency** immediate delivery
7. ✅ You're implementing **publish-subscribe** directly

**Example**: Breaking news alert
- News source publishes to SNS
- Multiple subscribers get email, SMS, mobile notifications immediately
- If email is down, it doesn't affect SMS subscriber

### Use **EventBridge** When:
1. ✅ You need **sophisticated event routing** with rules
2. ✅ You want to **filter events** before delivery
3. ✅ You need **event transformation** before processing
4. ✅ You're integrating **AWS services** natively
5. ✅ You need **cross-account** event routing
6. ✅ You want **event replay** and archival
7. ✅ You need **schema validation** for events
8. ✅ You want **dead-letter queues** with built-in retry
9. ✅ You're building **serverless event-driven** architectures

**Example**: Comprehensive monitoring system
- EC2, RDS, Lambda emit events to EventBridge
- Rules filter: "production events" → Slack
- Rules filter: "errors" → PagerDuty
- Rules filter: "all events" → S3 for archival
- Events transformed before delivery

---

## Real-World Examples

### Scenario 1: E-Commerce Checkout Flow

```
Traditional Approach (No Messaging):
Customer Checkout → Payment → Inventory → Notification → Shipping
                                    ↓
                              ALL MUST SUCCEED

Problems: If inventory fails, payment is wasted. Single point of failure.
```

```
With SQS + SNS + EventBridge:

1. Customer clicks "Buy" → API Gateway
2. Payment processed → Event published to EventBridge
3. EventBridge routes to three targets:

   Target 1: SQS (Inventory Queue)
   - Workers deduct inventory asynchronously
   - If it fails, message retries from DLQ
   
   Target 2: SNS (Notifications Topic)
   - Sends email receipt immediately
   - Sends SMS to customer
   - Notifies internal team
   
   Target 3: Lambda (Shipping Integration)
   - Calls shipping API asynchronously
   - Transformed event includes only needed fields

Result: Payment is processed immediately, other steps happen asynchronously
```

### Scenario 2: IoT Sensor Data Processing

```
IoT Sensors send temperature data → EventBridge

EventBridge Rules:
├─ Rule: Temperature > 40°C
│  └─ Target: SNS → Alert SMS to ops team
│
├─ Rule: All sensor data
│  └─ Targets:
│     ├─ SQS → Analytics processing queue
│     ├─ DynamoDB → Store latest readings
│     └─ S3 → Archive for analysis
│
└─ Rule: Specific sensor offline
   └─ Target: Lambda → Send Slack notification
```

### Scenario 3: Microservices Data Sync

```
Service A (User Service) → EventBridge
                          ↓
           When user created/updated
                          ↓
     ┌────────────────────┼────────────────────┐
     ↓                    ↓                    ↓
Service B (Order)    Service C (Stats)   Service D (Email)
  (SQS queue)       (SNS → Lambda)        (SNS → Email)

Service B: Can retry, process in batches
Service C: Real-time Lambda processing
Service D: Instant email notification
```

---

## Interview Q&A

### Q1: When would you use SQS over SNS?
**A**: Use SQS when you need **guaranteed message delivery with persistence**, you want to **decouple systems**, and typically **one consumer** processes each message. Example: Order processing where you can't lose orders and want buffering during traffic spikes.

### Q2: What's the key difference between SNS push and SQS pull?
**A**: SNS is **push-based** - it immediately sends to all subscribers when message arrives. SQS is **pull-based** - consumers poll the queue whenever ready. This makes SQS better for buffering and SQS better for guaranteeing delivery.

### Q3: Why combine SQS + SNS?
**A**: SNS + SQS together gives you the best of both worlds:
- SNS for fan-out to multiple subscribers
- SQS for queuing and retry logic
- SNS sends to SQS queue, queue handles retry/DLQ

### Q4: When is EventBridge better than SNS + SQS?
**A**: EventBridge when you need:
1. **Intelligent routing** - Different events to different targets based on rules
2. **Event filtering** - Only process specific events matching patterns
3. **Event transformation** - Modify event payload before delivery
4. **Integration** - Native support for 90+ AWS services and SaaS
5. **Event replay** - Store and replay events later

### Q5: Can EventBridge guarantee message ordering?
**A**: EventBridge provides **best-effort ordering per resource** (like per EC2 instance). For strict FIFO ordering, use SQS FIFO queues instead.

### Q6: What happens if SNS subscriber is offline?
**A**: The message is **LOST**. SNS doesn't store messages. Solution: Use SQS as a dead-letter queue or subscribe with SQS queue first, which has retry logic.

### Q7: How do you handle failed message delivery?
**A**: 
- **SQS**: Automatic retry with visibility timeout, then goes to DLQ
- **SNS**: No built-in retry (use SQS DLQ)
- **EventBridge**: Built-in DLQ per target, automatic retry

### Q8: What's the cost difference?
**A**:
- **SQS**: $0.40 per million requests
- **SNS**: $0.50 per million notifications
- **EventBridge**: Free for 10M events/month, then $1 per million events

### Q9: EventBridge vs Lambda as event router?
**A**: EventBridge when you have multiple event sources/targets and complex routing. Lambda when you need custom logic to determine routing.

### Q10: Can you use all three together?
**A**: Yes! Example:
- EventBridge receives events from AWS services
- Rules filter and transform events
- Routes to SNS for notifications and SQS for processing

---

## Decision Flow Chart

```
START: Which AWS messaging service?
│
├─ Do you need to queue messages and retry?
│  ├─ YES → SQS ✓
│  └─ NO → Continue
│
├─ Do you need immediate notification to many endpoints?
│  ├─ YES → SNS ✓
│  └─ NO → Continue
│
├─ Do you need intelligent event routing with filtering?
│  ├─ YES → EventBridge ✓
│  └─ NO → Reconsider your architecture
│
├─ Need both fan-out AND guaranteed delivery?
│  └─ Use SNS → SQS pattern
│
└─ Need complex workflows with multiple conditions?
   └─ Use EventBridge with multiple rules and targets
```

---

## Key Takeaways for Interview

1. **SQS** = Queue (buffering, retry, decouple) → **Workers poll for work**
2. **SNS** = Broadcast (notifications, fan-out) → **Instant push to many**
3. **EventBridge** = Smart Router (rules, filters, transform) → **Conditional routing**

Remember: They solve different problems!
- SQS solves: "How do I process tasks reliably?"
- SNS solves: "How do I notify multiple parties?"
- EventBridge solves: "How do I route events intelligently?"
