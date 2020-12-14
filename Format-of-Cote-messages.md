# Format of Cote messages

Cote of based on [discover](https://github.com/joelguittet/c-discover/wiki/Format-of-Discover-messages) and [axon](https://github.com/joelguittet/c-axon/wiki/Format-of-Discover-messages) messages. The purpose of this page is to indicate the format of messages. A description of the fields is done.

## Discover message

Discover message is a discover Hello message with a specific advertisement object, as shown below (publisher and monitor use cases).
```
{
   "event":"hello",
   "pid":"30b0b13a-92fb-48fc-9384-ef83f254d5d5",
   "iid":"e9ca2668-d51c-4344-9741-f11733a09cf3",
   "hostName":"kubuntu-VirtualBox",
   "data":{
      "isMaster":false,
      "isMasterEligible":true,
      "weight":-0.1607815703,
      "address":"0.0.0.0",
      "advertisement":{
         "type":"service",
         "name":"publisher",
         "broadcasts":[
            "hello"
         ],
         "key":"$$",
         "axon_type":"pub-emitter",
         "port":45199
      }
   }
}
```
```
{
   "event":"hello",
   "pid":"8c503e2c-3077-421b-9ef7-a146fc3f7b05",
   "iid":"3291968f-2ebf-4121-b58d-4413cea9b4ba",
   "hostName":"kubuntu-VirtualBox",
   "data":{
      "isMaster":true,
      "isMasterEligible":true,
      "weight":-0.1607557088,
      "address":"0.0.0.0",
      "advertisement":{
         "type":"monitor",
         "name":"monitor",
         "key":"$$",
         "port":0
      }
   }
}
```

The type is "service" except for MON configuration. The name of the instance is provided. Data provided or requested is indicated with "broadcasts" (PUB), "subscribesTo" (SUB), "requests" (REQ) or "respondsTo" (REP) array. The encryption key and the axon instance type are indicated. Finally, the port (PUB and REP configurations) bounded by the axon instance is indicated and will permit clients interested by the provided content to connect.

## Axon message

### Pub / Sub

Pub instances distribute messages to all connected Sub clients using a broadcast mechanism. Messages are sent each time to all available sockets. Pub instances have no queuing mechanism.

Sub instances receives messages from Pub servers.

Sub instances may optionally subscribe to one or more "topics" (the first multipart value), using string patterns or regular expressions.

The format of messages transmitted by Pub instances is the following.

```
+-----------+-------------+-------------+-------+-------------+
| Fulltopic | AMP field 1 | AMP field 2 | ..... | AMP field N |
+-----------+-------------+-------------+-------+-------------+
```

Where "Fulltopic" is an AMP string field according to the following format: `message::<namespace>::<topic>`. Namespace is chosen using `cote_set_option` function and topic for each message sent using `cote_send`.

## Req / Rep

Req instances distribute messages to connected Rep servers using a Round-Robin mechanism. Messages are sent each time to the next available socket. Req instances have also a queuing mechanism to handle loss of connections and send them upon the next connection. A timeout is specified to wait the reply.

Rep instances receives messages from Req clients and reply (or not).

The format of messages transmitted by Req instances is the following.

```
+------+----------------+
| Data | `pid:id` field |
+------+----------------+
```

Where "Data" is an AMP json field (no other format supported) with an additional string "type" containing the wanted topic of the message. Namespace is not used at all.

The `pid:id` field is provided by axon. It is a string built with the `pid` of the process and a unique integer `id` which is a simple counter starting from 0 and increment by 1 each time a message is sent.

The format of messages transmitted by Rep instances in response to the above message is the following.

```
+------+----------------+
| Data | `pid:id` field |
+------+----------------+
```

Where "Data" is an AMP json field (no other format supported) with an additional string "type" containing the wanted response topic of the message (which is necessary the same topic provided in the request). Namespace is not used at all.

The `pid:id` field is a copy of the `pid:id` field transmitted by the Req message. This permits axon to perform a verification of the sender using the `pid` and to provide the response to the right request using the `id`.