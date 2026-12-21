# Kubernetes Data Pipeline Setup Guide

This guide helps you set up a complete data pipeline using Kubernetes with various monitoring, logging, and data processing components.

## Architecture Overview

* **Data Ingestion**
  * **Source:** Raw text files are stored in an **MinIO** (S3-compatible) bucket.
  * **Ingestion Tool:** The **Lenses S3 Source Connector** for Kafka Connect reads the files and streams them into a Kafka topic.

* **Stream Processing**
  * **Tool:** A custom application or consumer.
  * **Function:** Consumes the raw text data, simulates text processing (e.g., NLP, sentiment analysis, data enrichment), and produces the refined results to a new Kafka topic.

* **Data Sinking & Indexing**
  * **Destination:** Processed data is persisted in **Elasticsearch** for powerful search and analytics.
  * **Ingestion Tool:** The **Confluent Elasticsearch Sink Connector** for Kafka Connect streams the data from Kafka into Elasticsearch indices.

* **Observability & Monitoring**
  * **Metrics:** System, JVM, and custom application metrics are collected and visualized using **VictoriaMetrics**.
  * **Logging:** All application and infrastructure logs are centralized, stored, and analyzed using **VictoriaLogs**.

MinIO S3 → Kafka Connect S3 Source → Kafka → Microservice → Kafka Connect ElasticSearch Sink → ElasticSearch/Kibana
│
└── VictoriaMetrics (Monitoring) + VictoriaLogs (Logging) + Grafana (Visualization)

![text-processing overview](images/text-processing.png)

## Requirements

* docker
* kubectl
* kind cli
* helm

## Setup real-time pipeline

### 1. Kubernetes Cluster Setup

Run the following command to create a Kubernetes cluster with 1 control-plane node and 3 worker nodes:

```bash
./cluster-setup.sh
```

Components deployed:

* Ingress-nginx

* MetalLB

* 4 proxy image repositories in Docker containers

### 2. Deploy VictoriaMetrics kubernetes stack with Grafana and VictoriaLogs Datasource

Run `./setup-vm.sh`

Grafana Access:

* Login: admin

* Get Password: `kubectl get secret --namespace victoria-metrics vm-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo`

### 3. Ingress Nginx Setup

Run `setup-nginx.sh`

Recommended Dashboard:

* [Kubernetes Nginx Ingress Controller Dashboard (ID: 14314)](https://grafana.com/grafana/dashboards/14314-kubernetes-nginx-ingress-controller-nextgen-devops-nirvana/)

### 4. VictoriaLogs with Vector

Run `./setup-vl.sh`

### 5. MinIO Storage Setup

Run `./setup-minio.sh`

MinIO Console Access:

* URL: <http://minio-console.kind.cluster>

* Login: minio

* Password: minio123

Recommended Dashboards:

* [MinIO Bucket Dashboard (ID: 19237)](https://grafana.com/grafana/dashboards/19237-minio-bucket-dashboard/)

* [MinIO Cluster Dashboard (ID: 13502)](https://grafana.com/grafana/dashboards/13502-minio-dashboard/)

### 6. ElasticSearch and Kibana

Run `./setup-elastic.sh`

Kibana Access:

* URL: <http://kibana.kind.cluster>

* Login: elastic

* Get Password: `kubectl get secret elasticsearch-es-elastic-user -n elastic -o go-template='{{.data.elastic | base64decode }}'`

Recommended Dashboards:

* [ElasticSearch Overview (ID: 14191)](https://grafana.com/grafana/dashboards/14191-elasticsearch-overview/)

* [Kibana Monitoring (ID: 21420)](https://grafana.com/grafana/dashboards/21420-kibana-monitoring/)

## Kafka Ecosystem Setup

### 7. Kafka Cluster and Schema Registry

Deploy 3 Kafka brokers, 3 Kafka KRaft control nodes, and Schema Registry:

Run `./setup-strimzi.sh`

The script installs the Strimzi Kafka operator (OCI Helm chart), deploys the KRaft Kafka cluster, creates the `registry-schemas` KafkaTopic and `confluent-schema-registry` KafkaUser, installs the `ssr-operator` Helm release, applies the `StrimziSchemaRegistry` CR, and exposes the Schema Registry through the nginx Ingress at `https://schema.kind.cluster`.

Components Deployed:

* Kafka Cluster in `kafka` namespace

* Schema Registry (accessible at `https://schema.kind.cluster`)

* KafkaUser: `confluent-schema-registry`

* KafkaTopic: `registry-schemas`

* Operator: `ssr-operator` (2 replicas by default, leader-elected)

* **Warning** Schema Registry uses HTTP/2

The Schema Registry is deployed using the [`StrimziSchemaRegistry`](https://github.com/Randsw/schema-registry-operator-strimzi) custom resource (`apiVersion: strimziregistryoperator.randsw.code/v1beta1`, `kind: StrimziSchemaRegistry`). The operator watches the referenced Strimzi `Kafka`, `KafkaUser`, and `KafkaTopic` CRs and reconciles automatically when they change.

The CR must carry the `strimzi.io/cluster: <kafka-cr-name>` label, and its `metadata.name` must be a valid RFC 1123 label (at most 63 characters). Except for `PLAINTEXT`, the `KafkaUser` must have exactly the same name as the CR and live in the same namespace.

Its main `spec` fields are:

| Field | Description | Default |
|-------|-------------|---------|
| `listener` | Kafka listener name used to connect to the brokers; it must exist on the `Kafka` CR | `tls` |
| `securityprotocol` | Kafka security protocol: `SSL` (mTLS), `SASL_SSL` / `SASL_PLAINTEXT` (SCRAM-SHA-512), `PLAINTEXT` | `SSL` |
| `compatibilitylevel` | Schema compatibility level: `none`, `backward`, `backward_transitive`, `forward`, `forward_transitive`, `full`, `full_transitive` | `forward` |
| `securehttp` | Enable TLS on the Schema Registry REST API (pod port `8085` instead of `8081`) | `false` |
| `clientauth` | Enable mutual TLS (mTLS) on the REST API; only valid when `securehttp` is `true`; clients must present a certificate signed by the Kafka cluster CA | `false` |
| `tlssecretname` | Name of a user-provided secret holding the REST API TLS key/cert (JKS/PKCS12 keystore or `kubernetes.io/tls` PEM secret). Empty means the operator generates a per-registry `<name>-tls` JKS keystore signed by the Kafka cluster CA and renews it automatically. Mutually exclusive with `certificate` | `""` |
| `certificate` | Ask the operator to manage a cert-manager `Certificate` for the REST API (`issuerRef`, `duration`, `renewBefore`, `dnsNames`). Requires `securehttp: true`, cert-manager installed, and is mutually exclusive with `tlssecretname` | — |
| `keystoretype` | Keystore format of the user-provided `tlssecretname` secret: `JKS` or `PKCS12`; ignored for PEM secrets and when `tlssecretname` is empty | `JKS` |
| `heapopts` | JVM heap options in `-Xms<size>`, `-Xmx<size>`, or `-Xms<size> -Xmx<size>` form with `k/K`, `m/M` or `g/G` units (e.g. `-Xms512m -Xmx2g`) | `-Xms512M -Xmx512M` |
| `kafkastoretopic` | Name of the Kafka topic used to store schemas (must match the deployed `KafkaTopic`). The topic and its schemas are retained when the CR is deleted | `registry-schemas` |
| `kafkastoretopicreplicationfactor` | Replication factor used when Schema Registry auto-creates the storage topic; must be `>= 1` and not exceed the Kafka broker count. Unset defaults to the broker count on one- and two-broker clusters and otherwise keeps Confluent's built-in default | `3` (Confluent default) |
| `schemaregistrygroupid` | Kafka consumer group id used by Schema Registry (must match the `KafkaUser` ACL group prefix) | `schema-registry` |
| `mastereligibility` | Whether this instance is eligible to be elected Schema Registry master/leader (`leader.eligibility`) | `true` |
| `replicas` | Desired number of Schema Registry replicas (minimum `1`). When unset the operator starts one replica but preserves manual scaling (`kubectl scale`/HPA); setting it makes the CR the source of truth. With `securehttp: true` and `replicas > 1` the operator renders per-ordinal resources (maximum `16`) | `1` when unset |
| `configuration` | Map of arbitrary Confluent Schema Registry properties in dotted form (e.g. `kafkastore.timeout.ms`); each key becomes a `SCHEMA_REGISTRY_*` env variable; operator-managed/reserved keys are ignored with a `ConfigKeyOverridden` Warning event | — |
| `service` | Managed Service tuning: `type` (`ClusterIP`, `NodePort`, `LoadBalancer`), `port`, `nodeport`, `annotations`, `labels`. `nodeport` requires a non-`ClusterIP` type | `ClusterIP`, port `80` (HTTP) / `443` (TLS) |
| `networkpolicy` | NetworkPolicy for Schema Registry pods: `enabled`, `allowcrossnamespaceingress` (internal Kafka listeners only; allows in-namespace ingress, Kafka egress and DNS on port 53) | `enabled: false` |
| `template` | Standard Kubernetes pod template (required). The operator merges its managed values with your container env, volume mounts, volumes, pod labels and annotations | — |

* `SSL` requires a `KafkaUser` named after the CR with `authentication.type: tls` (used by this setup). Strimzi 1.4.0 writes PEM keys `ca.crt`, `user.crt`, `user.key`; PEM-only secrets and legacy PKCS12 secrets with `user.p12`/`user.password` are supported.
* `SASL_SSL` and `SASL_PLAINTEXT` require a `KafkaUser` named after the CR with `authentication.type: scram-sha-512`.
* `PLAINTEXT` requires no user secret.
* `clientauth: true` without `securehttp: true` is rejected (`InvalidSpec`, reason `ClientAuthRequiresSecureHTTP`) and reconciliation is skipped until fixed.
* `certificate` requires `securehttp: true` and is mutually exclusive with `tlssecretname`. The operator creates a `Certificate` named after the CR with secret `<name>-cm-tls`; missing cert-manager reports `CertManagerUnavailable`, an unissued certificate reports `CertificateNotReady`.
* User-provided `tlssecretname` secrets must match one of these shapes (all keys non-empty):
  * JKS (default `keystoretype: JKS`): `tls-keystore.jks`, `keystore_password`, `key_password`
  * PKCS12 (`keystoretype: PKCS12`): `tls-keystore.p12`, `keystore_password`, `key_password`
  * `kubernetes.io/tls` PEM: `tls.crt`, `tls.key` (optional `ca.crt`); the operator converts it to a derived JKS secret
* An invalid or missing `tlssecretname` secret reports `Ready=False` with reason `InvalidTLSSecret` and no Deployment is rendered until it is fixed.
* Operator-managed REST API certificates are valid for one year and renewed automatically when fewer than 30 days remain; a renewal rolls the Schema Registry pods. The operator supports Strimzi cluster CAs using RSA or ECDSA keys (not Ed25519). With `clientauth`, REST clients are always verified against the Strimzi cluster CA; `spec.certificate` separates only the serving CA.
* `replicas > 1` with `securehttp: true` uses the per-ordinal topology: one Deployment `<name>-<i>`, one headless Service `<name>-<i>` and one per-replica TLS secret (`<name>-tls-<i>` or a per-ordinal cert-manager/JKS pair) per ordinal, with stable `<name>-<i>.<namespace>.svc` identities. Maximum is `16`; the shared `tlssecretname` cannot be used in this mode (`ReplicasRequirePerReplicaTLS`, `InvalidSpec`). The existing `<name>` ClusterIP Service still load-balances across all replicas. Per-replica readiness is exposed in `status.ordinalReplicas`. Plain HTTP replicas are unbounded.
* When the storage topic is managed by a Strimzi `KafkaTopic` CR, the operator validates `partitions: 1`, `cleanup.policy: compact`, enough replicas, and `min.insync.replicas` before rendering the Deployment; a wrong topic reports `InvalidStorageTopic` and is re-checked when the `KafkaTopic` changes. The operator never creates or deletes the topic.
* The operator creates a `PodDisruptionBudget` `<name>-pdb` with `maxUnavailable: 1`, adds a default `preStop` (`sleep 5`) hook to the first container, and applies secure pod defaults (`runAsNonRoot`, `RuntimeDefault` seccomp, no privilege escalation, all capabilities dropped, `fsGroup: 1000`, `automountServiceAccountToken: false`) unless `spec.template` overrides them. CRD admission rejects a template with no containers, a missing first-container image, privileged containers/init containers, `hostNetwork`, or `hostPath` volumes.
* When multiple CRs share the same Kafka cluster, default `kafkastoretopic` and `schemaregistrygroupid` values make them one logical Schema Registry cluster; use distinct values for isolated registries.

The setup script deploys the Schema Registry image through `spec.template` (`confluentinc/cp-schema-registry:8.4.1`, the current recommended line). Older 7.6.x images remain supported; Schema Registry 8.x requires Kafka 3.x+ broker protocol compatibility.

Example of the optional fields:

```yaml
spec:
  # ...
  replicas: 2
  configuration:
    kafkastore.timeout.ms: "30000"
  service:
    type: ClusterIP
    annotations:
      prometheus.io/scrape: "true"
      prometheus.io/port: "8085"
  networkpolicy:
    enabled: false
  # certificate:
  #   issuerRef:
  #     name: my-ca-issuer
  #     kind: ClusterIssuer
  #   duration: 2160h
  #   renewBefore: 720h
```

#### Schema Registry status

The operator sets a `Ready` condition and `status.status`:

| `status.status` | Meaning |
|-----------------|---------|
| `Ok` | The Deployment(s) converged to the desired replica count and all replicas are ready. |
| `NotReady` | Starting, unavailable, scaling, or not yet converged. |
| `InvalidSpec` | Invalid spec combination (for example `clientauth` without `securehttp`, invalid multi-replica HTTPS, invalid name/label/configuration). |
| `InvalidTLSSecret` | The user-provided TLS secret is missing or does not match a supported shape. |
| `InvalidStorageTopic` | The managed storage `KafkaTopic` violates the required configuration; fix the topic and the watch re-triggers reconciliation. |
| `ReconcileError` | The last reconciliation failed; the `Ready` condition message contains the cause. |

Status also surfaces `observedGeneration`, `replicas`, `readyReplicas`, `ordinalReplicas` (multi-replica HTTPS), `deploymentStrategy`, `deploymentPaused`, `revisionHistoryLimit`, and `minReadySeconds`. Inspect the CR with:

```bash
kubectl get strimzischemaregistries -n kafka
kubectl describe strimzischemaregistry confluent-schema-registry -n kafka
```

With the Helm chart's default `restChecks.enabled=true`, the operator also queries the Schema Registry REST API after the Deployment is ready: it maintains a `Serving` condition (`True` only when the registry answers `READWRITE`), makes `Ready` require serving, and converges live compatibility-level changes with `PUT /config`. The check is skipped when REST mTLS (`clientauth: true`) is enabled or the serving certificate cannot be verified.

#### Operator deployment and metrics

The `ssr-operator` Helm chart installs the operator only (the Schema Registry image comes from `spec.template`). Defaults include 2 operator replicas with leader election (Lease `94c1580d.randsw.code`), a `PodDisruptionBudget` (`maxUnavailable: 1`), soft hostname spreading/anti-affinity, a metrics Service, and live REST checks. Notable Helm values:

* `rbac.namespaceScoped=true` switches to namespaced RBAC and watches only the release namespace (default `false`, cluster-wide).
* `restChecks.enabled=false` disables live REST checks (default `true`).
* `metrics.secure=false` serves operator metrics over plain HTTP without authn/authz (default `true`, HTTPS with authn/authz; scrapers need a token allowed to `get` `/metrics`).

Operator metrics exposed by default:

| Metric | Type | Description |
|--------|------|-------------|
| `strimzi_schema_registry_instance_current_count` | Gauge | Current number of `StrimziSchemaRegistry` instances. |
| `strimzi_schema_registry_reconcile_errors_total` | Counter | Total reconciliation errors. |
| `strimzi_schema_registry_secret_rotation_total` | Counter | Total secret rotation events. |
| `strimzi_schema_registry_deployment_update_total` | Counter | Total Deployment updates. |

The operator targets Kubernetes 1.32–1.37 with Strimzi 1.4.0.

### 8. Kafka Connectors

#### S3 Source Connector

##### Build S3 Connector Image

* Build Docker image: `docker build -t <your-repo>/<your-image-name>:<your-tag> -f kafka-s3-source-connector/Dockerfile .`

For example: `docker build -t ttl.sh/randsw-strimzi-connect-s3-4.1.0:24h -f kafka-s3-source-connector/Dockerfile .`

* Push to your docker registry

##### Configure S3 Connector

1. Set your connector image in KafkaConnect spec

##### Deploy S3 Connector

```bash
./setup-kafka-connect-s3.sh
```

#### ElasticSearch Sink Connector

##### Build ElasticSearch Connector Image

* Build Docker image: `docker build -t <your-repo>/<your-image-name>:<your-tag> -f kafka-elasticsearch-sink-connector/Dockerfile .`

For example: `docker build -t ttl.sh/randsw-strimzi-connect-elastic-4.1.0:24h -f kafka-elasticsearch-sink-connectorDockerfile .`

* Push to your docker registry

##### Configure ElasticSearch Connector

1. Set your connector image in KafkaConnect spec

##### Deploy ElasticSearch Connector

```bash
./setup-kafka-connect-elastic.sh
```

#### 9. Example Microservice

Deploy a real-time data processing microservice that:

* Consumes raw data from Kafka topics

* Validates, enriches, filters, and transforms data

* Produces processed data to downstream topics

```bash
# Create Kafka user for microservice
kubectl apply -f consumer-producer/manifests/kafka-user.yaml

# Deploy microservice
kubectl apply -f consumer-producer/manifests/deployment.yaml
```

## Pipeline Testing

Generate test data to validate the entire pipeline:

```bash
cd minio-json-generator && go run main.go
```

Verify data appears in ElasticSearch indices.
![alt text](images/image.png)

| Component | Purpose | Access URL |
|-----------|---------|------------|
| Grafana | Monitoring & Visualization | <http://grafana.kind.cluster> |
| Kibana | ElasticSearch UI & Analytics | <http://kibana.kind.cluster> |
| MinIO Console | S3 Storage Management | <http://minio-console.kind.cluster> |
| Schema Registry | Kafka Schema Management | <https://schema.kind.cluster> |

## Security Notes

* All passwords are retrieved from Kubernetes secrets

* Schema Registry exposes the REST API over HTTPS (operator-managed Kafka-cluster-CA certificate, cert-manager `spec.certificate`, or a user-provided TLS secret) and connects to Kafka with SSL/mTLS by default

* Kafka users are managed via Strimzi KafkaUser CRD

* Ingress controllers provide external access with proper routing

## Troubleshooting

* Verify all pods are running: kubectl get pods -A

* Check ingress routes: kubectl get ingress -A

* View logs for specific components using kubectl logs

* Validate Kafka connectivity and topic creation

* Confirm MinIO bucket creation and file uploads

This setup creates a scalable and resilient data processing system with comprehensive monitoring and logging capabilities.
