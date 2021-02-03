### Server Configuration

### Sample config
```yaml
ingress:
  grpc01:
    type: grpc
    config:
      addr: ":8085"

ingestion:
  elasticsearch01:
    type: "elasticsearch"
    config:
      urls:
        - http://localhost:9200
      index: tcpdog

geo:
  type: "maxmind"
  config:
    path-city: "/var/maxmind/GeoLite2-City.mmdb"
    path-asn: "/var/maxmind/GeoLite2-ASN.mmdb"
    level: city-loc-asn

flow:
  - ingress: grpc01
    ingestion: elasticsearch01
    serialization: spb
```

### Define an ingress

```yaml
ingress:
  INGRESS_PROFILE_NAME:
    type: VALID_INGRESS_TYPE
    config:
      VALID_CONFIG_KEY: VALID_CONFIG_VALUE
```
Valid ingress type:
- grpc
- kafka

### Define an ingestion
```yaml
ingestion:
  INGESTION_PROFILE_NAME:
    type: VALID_INGESTION_TYPE
    config:
      VALID_CONFIG_KEY: VALID_CONFIG_VALUE
```
Valid ingestion type
- influxdb
- elasticsearch

### Define a flow

``` yaml
flow:
  - ingress: INGRESS_PROFILE_NAME
    ingestion: INGESTION_PROFILE_NAME
    serialization: SERIALIZATION_TYPE
```
Valid serialization:
- json
- pb (protobuf)
- spb (struct protobuf)

### Define Geo / Maxmind
```yaml
geo:
  type: "maxmind"
  config:
    path-city: PATH_TO_GeoLite2-City.mmdb
    path-asn: PATH_TO_GeoLite2-ASN.mmdb
    level: INFO_LEVEL
```
Valid info levels:
- asn
- city
- city-asn
- city-loc
- city-loc-asn