### tcpdog yaml config
```yaml
config:
  url: URL # InfluxDB server base URL
  org: ORGANIZATION_NAME # default: empty
  bucket: BUCKET_NAME # the bucket or database name
  token: TOEKN # authentication token
  timeout: TIMEOUT # default 
  maxRetries: MAX_RETRIES # sets maximum count of retry attempts of failed writes, default: 10
  batchSize: BATCH_SIZE # number of points sent in single request, default: 200
  workers: WORKERS_NUMBER # number of workers to deserialize data to influxdb point, default: 2
  geoField: TCP_FIELD # tcp field supposed to resolve to Geo, default: SAddr
  tlsConfig: TLS_Config # TLS configuration, check TLS config page
```
[TLS Config](https://github.com/mehrdadrad/tcpdog/wiki/tls-config)

InfluxDB with docker
```
docker run --name=influxdb -d -p 8086:8086 -v $PWD:/var/lib/influxdb influxdb 
```