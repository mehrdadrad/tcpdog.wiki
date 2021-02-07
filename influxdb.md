### tcpdog yaml config
```yaml
config:
  url: # InfluxDB server base URL
  org:
  bucket:
  token: TOEKN # authentication token
  timeout: TIMEOUT # default 
  maxRetries: # sets maximum count of retry attempts of failed writes
  batchSize: # number of points sent in single request
  workers:
  geoField: TCP_FIELD # tcp field supposed to resolve to Geo, default: SAddr
  tlsConfig: TLS_Config # TLS configuration, check TLS config page
```


InfluxDB with docker
```
docker run --name=influxdb -d -p 8086:8086 -v $PWD:/var/lib/influxdb influxdb 
```