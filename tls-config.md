### TLS config

|key                 | description                                                                         |
|--------------------|-------------------------------------------------------------------------------------|
|enabled             | Enable or disable the TLS configuration.                                            |
|insecureSkipVerify  | It controls whether a client verifies the server's certificate chain and host name. |
|caFile              | If caFile is empty, Panoptes uses the host's root CA set.                           |
|certFile            | The certificate file contain PEM encoded data.                                      |
|keyFile             | The private key file contain PEM encoded data.                                      |


##### Sample TLS config:
```yaml
tlsConfig:
    enabled": true 
    insecureSkipVerify": true 
    caFile: /etc/tcpdog/certs/ca.pem
    certFile": /etc/tcpdog/cert.pem
    keyFile": /etc/tcpdog/key.pem 
    
```        