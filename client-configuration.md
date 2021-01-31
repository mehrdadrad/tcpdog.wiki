### Simple example
The below configuration exports the fields which defined under latency profile and print them out on the console once a TCP connection became close. you can check out other examples [here](/scripts/examples).
```yaml
tracepoints:
  - name: sock:inet_sock_set_state
    fields: latency
    tcp_state: TCP_CLOSE
    inet: [4,6]
    egress: console

fields:
  latency:
     - name: PID
     - name: Task
     - name: SAddr
     - name: RTT
     - name: TotalRetrans

egress:
  console:
    type: console
    config:
      output: stdout  
```

### Define a tracepoint

```yaml
tracepoints:
  - name: VALID_TCP_TRACEPOINT
    fields: FIELDS_PROFILE
    tcp_state: VALID_TCP_STATE
    sample: SAMPLING_RATE
    inet: [IP_VERSION]
    egress: OUTPUT_PROFILE
```
### Define a fields profile
```yaml
fields:
  FIELDS_PROFILE_NAME:
     - name: VALID_FIELD_NAME
       math: OPTIONAL_MATH
       filter: OPTIONAL_FILTER
```
### Define a egress profile
```yaml
egress:
  EGRESS_PROFILE_NAME:
    type: VALID_EGRESS_TYPE
    config:
      VALID_CONFIG_KEY: VALID_CONFIG_VALUE
```

### Valid TCP tracepoint
```
- sock:inet_sock_set_state
- tcp:tcp_retransmit_skb
- tcp:tcp_destroy_sock
- tcp:tcp_send_reset
- tcp:tcp_receive_reset
- tcp:tcp_probe
```

for more information I suggest you to check [this post](http://www.brendangregg.com/blog/2018-03-22/tcp-tracepoints.html) from Brendan Gregg's Blog.
 
### Valid TCP states
```
- TCP_ESTABLISHED
- TCP_SYN_SENT
- TCP_SYN_RECV
- TCP_FIN_WAIT1
- TCP_FIN_WAIT2
- TCP_TIME_WAIT
- TCP_CLOSE
- TCP_CLOSE_WAIT
- TCP_ALL
```
### Valid egress types
```
- grpc-pb
- grpc-spb
- kafka
- console
- jsonl
- csv
```





