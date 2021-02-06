### Elasticsearch
### Creates tcpdog index

```json
PUT tcpdog
{
  "mappings": {
    "properties": {
      "Timestamp": {
        "type":   "date",
        "format": "epoch_second"
      },
      "GeoLocation": {
        "type": "geo_point"
      }
    }
  }
}
```
### tcpdog yaml config
```yaml
config:
  urls:
    - ELASTICSEARCH_CLUSTER_ADDR
  username: HTTP_BASIC_AUTH
  password: HTTP_BASIC_AUTH
  geoField: TCP_FIELD # tcp field supposed to resolve to Geo, default: SAddr
  cloudID: CLOUD_ID # endpoint for the Elastic Service (https://elastic.co/cloud)
  apiKey: API_KEY # base64-encoded token for authorization; if set, overrides username and password
  index: INDEX_NAME # elasticsearch index name, default: tcpdog
  workers: WORKERS_NUMBER # number of marshaler workers
  flushBytes: FLUSH_BYTES # flush threshold in bytes, default: 5MB
  flushInterval: FLUSH_INTERVAL_SEC # periodic flush interval in second, default: 1 second
  tlsConfig: TLS_Config # TLS configuration, check TLS config page
```
[TLS Config](https://github.com/mehrdadrad/tcpdog/wiki/tls-config)

Single node cluster with docker
```
docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:7.10.2
```
Kibana with docker
```
docker run --link YOUR_ELASTICSEARCH_CONTAINER_NAME_OR_ID:elasticsearch -p 5601:5601 docker.elastic.co/kibana/kibana:7.10.2
```