### ClickHouse

### tcpdog yaml config
```yaml
config:
  dsName: DATA_SOURCE_NAME # default: tcp://127.0.0.1:9000
  table: TABLE_NAME # default: tcpdog
  geoField: TCP_FIELD # tcp field supposed to resolve to Geo, default: SAddr

  Columns: TABLE_COLUMNS
  Fields: TCP_FIELDS

  Connections: CONN_NUM # number of connections to database, default: 1
  Workers: WORKERS_NUM # number of workers to prepare data, default: 2

  BatchSize: BATCH_SIZE # default: 100
  FlushInterval: FLUSH_INTERVAL # in seconds, default: 1
  ConnTimeout: CONN_TIMEOUT # in seconds, default: 300
```
### sample config
```yaml
ingestion:
  clickhouse01:
    type: "clickhouse"
    config:
      table: tcpdog
      dsName: tcp://127.0.0.1:9000?username=&debug=false
      fields:
        - SAddr
        - RTT
        - TotalRetrans
        - DPort
      columns:
        - saddr
        - rtt
        - total_retrans
        - dport
```