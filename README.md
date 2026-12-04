# NanoDB

**A high-performance time-series KV database for massive, high-concurrency workloads.**

NanoDB is a next-generation time-series KV database built for the era of the Internet of Things. It combines the strengths of time-series databases and key-value stores, balancing performance, cost, and scalability — and empowering enterprise digital transformation.

```bash
$ nanodb
> INSERT cpu,host=server01 usage=0.64
> SELECT mean(usage) FROM cpu
name: cpu
time                 mean
----                 ----
2026-10-01T00:00:00Z 0.64
```

## The Problem

In an age where everything is connected, time-series data is exploding. Traditional solutions are trapped in an "impossible triangle" of performance, cost, and scalability:

- **Performance bottleneck** — write latency spikes under high concurrency; cross-year aggregation queries are painfully slow.
- **High cost** — weak compression and no hot/cold data tiering mean storage cost grows linearly with data volume.
- **Hard to scale** — monolithic architectures resist horizontal scaling; sharding is complex and expansion often requires downtime.

## Key Features

NanoDB fuses time-series and KV storage into one engine, with three core capabilities that break through the industry barrier.

### Extreme Read & Write Performance

- **1M+ data points/second** written on a single node (10M+ TPS class)
- Query latency reduced by **up to 90%**
- Complex aggregation queries answered in **under 1 second**

### Extreme Cost Efficiency

- Hybrid compression algorithms + intelligent hot/cold tiering
- **1:50 compression ratio**, cutting storage footprint by **80%+**
- Overall TCO reduced by **60%+**

### High Cardinality at Scale

- Handles **million-level tag dimensions** (10M+ cardinality)
- No index bloat — flexible, fine-grained multi-dimensional modeling

### Enterprise-Grade Capabilities

- **High availability & disaster recovery** — multi-replica synchronous replication, automatic failover, 99.99% availability, zero data loss
- **SQL support** — SQL-compatible syntax with a rich set of time-series functions, low learning curve
- **Security & compliance** — RBAC, full-link encryption, and audit logging

## Architecture

A lightweight four-layer distributed architecture — simple, efficient, and easy to deploy, operate, and scale.

| Layer                    | Responsibility                                                              |
| ------------------------ | --------------------------------------------------------------------------- |
| **Proxy (access layer)** | Stateless proxy for load balancing, routing, and authentication             |
| **Data nodes**           | Core read/write, compression, and persistence powered by an LSM-Tree engine |
| **Metadata service**     | Cluster topology, shard management, unified global metadata control         |
| **Storage layer**        | Local disk, SSD, and cloud object storage — flexible deployment options     |

## Quick Start

> Replace the example host, port, and image/tag below with the values from your own deployment.

```bash
# Start a NanoDB instance (example)
docker run -d --name nanodb -p 8086:8086 <your-nanodb-image>:<tag>
```

```sql
-- Write a data point
INSERT cpu,host=server01 usage=0.64

-- Query the average
SELECT mean(usage) FROM cpu
```

Deploy on Kubernetes with Docker / Helm for elastic scaling, rolling updates, and self-healing clusters.

## Ecosystem & Integration

NanoDB fits into your existing stack with no refactoring required.

- **Multi-protocol & multi-language** — InfluxDB and OpenTSDB protocols; Java / Python / Go / C++ SDKs; works with Telegraf, Fluentd, and other collectors.
- **Visualization** — native Grafana adapter; also compatible with Tableau and Power BI, ready out of the box.
- **Cloud-native** — one-click Docker / Helm deployment to Kubernetes.

## Use Cases

- **Industrial IoT (IIoT)** — real-time sensor data collection and analysis for predictive maintenance, higher efficiency and yield.
- **Financial risk control** — millisecond analysis of high-frequency trading data for anomaly detection and automated compliance audits.
- **IT monitoring** — full-stack monitoring of servers, networks, and applications with intelligent alerting and proactive fault prediction.
- **Connected vehicles & autonomous driving** — vehicle trajectories and sensor data for cloud + edge real-time compute and decisions.

## Why NanoDB

- **Proven performance** — validated in large-scale production under high concurrency and heavy data volumes.
- **Enterprise reliability** — financial-grade disaster recovery and security for 7×24 stable operation of core workloads.
- **Full-lifecycle service** — architecture consulting, deployment, and ongoing operations support from experts.
- **Significant cost savings** — hardware, manpower, and licensing optimized; 3-year TCO reduced by 50–70%.

## Documentation

Full documentation, SDK references, and deployment guides: <https://www.meicaihua.cn/>

## License

> Specify the license for this project (e.g., MIT, Apache-2.0, or a commercial license).
