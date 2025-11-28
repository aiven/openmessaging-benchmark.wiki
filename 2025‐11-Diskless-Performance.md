# 2025-11 Diskless Performance

Throuhgput: 1GiB in, 3GiB out

<img width="857" height="540" alt="omb-throughput" src="https://github.com/user-attachments/assets/29e220c8-4f21-42a6-b01d-b5ad4d79e188" />


## Setup

Aiven Kafka service creation:

```shell
KAFKA_SVC_NAME=ik-aws-1
CLOUD=aws-eu-central-1
avn service create -t kafka $KAFKA_SVC_NAME \
  --plan premium-6x-64-inkless \
  --cloud $CLOUD \
  -c tiered_storage.enabled=true \
  -c single_zone.enabled=false \
  -c kafka_diskless.enabled=true \
  -c kafka_version=4.0
```

Diskless configs:

```
inkless.control.plane.class=io.aiven.inkless.control_plane.postgres.PostgresControlPlane
inkless.control.plane.connection.string=jdbc\:postgresql\://...
inkless.control.plane.max.connections=3
inkless.control.plane.read.connection.string=jdbc\:postgresql\://...
inkless.control.plane.read.max.connections=30
inkless.control.plane.write.connection.string=jdbc\:postgresql\://...
inkless.control.plane.write.max.connections=2

inkless.produce.commit.interval.ms=250
inkless.produce.buffer.max.bytes=4194304

inkless.produce.upload.thread.pool.size=128
inkless.fetch.data.thread.pool.size=128
inkless.fetch.metadata.thread.pool.size=32

inkless.fetch.min.bytes=65536
inkless.fetch.max.wait.ms=250

inkless.storage.backend.class=io.aiven.inkless.storage_backend.s3.S3Storage
inkless.storage.s3.region=eu-central-1
inkless.storage.s3.aws.http.max.connections=300
```

PG plan: business-64

OMB Driver:

```yaml
"name": inkless
"driverClass": io.openmessaging.benchmark.driver.kafka.KafkaBenchmarkDriver
"topicConfig": |
  # Enable Diskless feature on topics
  diskless.enable=true
# Diskless topics are single-replica
"replicationFactor": 1
"commonConfig": |
  bootstrap.servers=ik-aws.avns.net:13213

  security.protocol=SSL
  ssl.keystore.type=PEM
  ssl.keystore.location=ik-aws-svc.pem
  ssl.truststore.type=PEM
  ssl.truststore.location=ik-aws-ca.pem

  # Define zone-affinity
  client.id=omb,diskless_az={zone.id}
  metadata.recovery.strategy=rebootstrap
  metadata.max.age.ms=60000
"producerConfig": |
  # Increase produce batching
  linger.ms=100
  batch.size=1000000
  # Recommended maximum to avoid increasing remote-storage latency with larger files
  max.request.size=4000000
"consumerConfig": |
  auto.offset.reset=earliest
  fetch.max.wait.ms=500
  # Contain fetch rate by waiting for 1MB of data before responding 
  fetch.min.bytes=4000000
  # Increase fetching batching
  fetch.max.bytes=64000000
  max.partition.fetch.bytes=8000000
```

OMB workload:

```yaml
name: 'w-inkless-1GiB-3xfanout'

# Duration
warmupDurationMinutes: 5
testDurationMinutes: 60

# Topic partition topology
topics: 1
partitionsPerTopic: 576

# Throughput
producerRate: 1048576

messageSize: 1024
useRandomizedPayloads: true
randomBytesRatio: 0.8
randomizedPayloadPoolSize: 1000

# Backlog
consumerBacklogSizeGB: 0

# Clients per topic
producersPerTopic: 144

subscriptionsPerTopic: 3
consumerPerSubscription: 144
```

## Results

### OMB dashboard

E2E Latency

<img width="769" height="333" alt="image" src="https://github.com/user-attachments/assets/410f2304-d08e-49ab-9deb-64564f8d7b1a" />

Max E2E latency percentiles distribution

<img width="769" height="496" alt="image" src="https://github.com/user-attachments/assets/33799adc-96a5-4c14-8bcc-b0a655b1a2ad" />

E2E P50

<img width="764" height="334" alt="image" src="https://github.com/user-attachments/assets/6c2ab1be-67a9-46b9-a06e-d2f9aef0cfbf" />

E2E P99

<img width="772" height="328" alt="image" src="https://github.com/user-attachments/assets/d8715b76-0568-4b73-afbb-6ed1ffcd35d9" />

Produce Latency

<img width="764" height="333" alt="image" src="https://github.com/user-attachments/assets/a1ef6785-6aee-4b69-a015-1f2fd9a5b572" />

Max Produce latency percentiles distribution

<img width="767" height="501" alt="image" src="https://github.com/user-attachments/assets/8d71aeed-6c19-4e25-a7a1-66c4a475eda9" />

Produce P50

<img width="760" height="332" alt="image" src="https://github.com/user-attachments/assets/d612d0f0-7ec7-47e5-a43e-68beb72ca467" />

Produce P99

<img width="765" height="329" alt="image" src="https://github.com/user-attachments/assets/0198abff-107e-44bf-b841-e5aa560d0ed5" />

Produce Delay Latency

<img width="763" height="333" alt="image" src="https://github.com/user-attachments/assets/c7f9d444-4b92-4b78-8250-e8f713a65786" />

Produce delay P50

<img width="764" height="332" alt="image" src="https://github.com/user-attachments/assets/5f3319f4-d325-407c-9ef2-94da8145af95" />

Produce delay P99

<img width="768" height="332" alt="image" src="https://github.com/user-attachments/assets/599b10f5-1a54-4c25-868b-3378f3d70639" />

Producer Metrics

<img width="1016" height="613" alt="image" src="https://github.com/user-attachments/assets/07f659bb-ded5-4722-a249-58b1d8266b1e" />

<img width="1016" height="614" alt="image" src="https://github.com/user-attachments/assets/6107f257-c06b-4487-937b-32cfe52213fc" />

<img width="510" height="614" alt="image" src="https://github.com/user-attachments/assets/addcc556-7c2d-432d-b068-72fdd579da05" />

Consumer Metrics

<img width="1018" height="613" alt="image" src="https://github.com/user-attachments/assets/c56ba031-16cc-4f9f-ae6a-c6de1ffa69df" />

### Kafka dashboard

<img width="1040" height="327" alt="image" src="https://github.com/user-attachments/assets/779bc807-c308-4c37-88fe-545368793a7c" />

CPU & Memory:

<img width="1034" height="595" alt="image" src="https://github.com/user-attachments/assets/34886adf-f923-4802-91d4-a351ffc8fe62" />

<img width="1031" height="318" alt="image" src="https://github.com/user-attachments/assets/7ba4a3c0-dc9d-4cf2-8ea5-32c94a1406b0" />

<img width="1038" height="164" alt="image" src="https://github.com/user-attachments/assets/0f61ccec-d1ef-40a7-8a61-88866d670ce1" />

Diskless metrics:

Upload file Latency (all percentiles):

<img width="1033" height="369" alt="image" src="https://github.com/user-attachments/assets/87c8d640-c264-4eb6-ba92-4e67ef07e531" />

Fetch file Latency (all percentiles):

<img width="1031" height="547" alt="image" src="https://github.com/user-attachments/assets/78c4ac59-eed3-4467-8986-d2197718c5b6" />

PG Control Plane queries:

<img width="1036" height="549" alt="image" src="https://github.com/user-attachments/assets/670285ca-b1df-48d0-b946-64970e341c17" />



S3:

<img width="1038" height="284" alt="image" src="https://github.com/user-attachments/assets/d0ee0cea-a161-43ed-9e37-a7dfc5e1ca05" />
