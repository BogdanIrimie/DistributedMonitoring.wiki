# Request example

```json
{
  "clientId" : "13",
  "command" : "security tls 192.168.0.101",
  "responseAddress" : "http://192.168.56.101:8008/jobFinished",
  "processors" : [
    "processors.XmlToJsonConverter", 
    "processors.TlsCiphersuitesFilter",
    "processors.TlsEcrypt2Level"
  ],
  "adapter" : "adapters.EventHubAdapter"
}
```


# Possible commands and filters that should be used

 Commands                  | Filters
---------------------------|---------------------
availability \<url\>         | HttpStatusCodeFilter \| HttpBodyFilter \| HttpStatusCodeABodyFilter
security tls \<url\>         | XmlToJsonConverter & TlsCiphersuitesFilter
security ecrypt2lvl \<url\>  | XmlToJsonConverter & TlsCiphersuitesFilter & Tlsrypt2Level
security open_ports \<url\>  | -


# Response example

```json
{
    "component": "5b3ed408-cb97-4ed0-bbc3-c38623a7010d",
    "data": {
        "url": "http://google.com",
        "httpStatusCode": "200"
    },
    "type": "metric",
    "object": "availability",
    "labels": [
        "userId-13",
        "jobId-564c64debee8ebc97150aa92"
    ],
    "timestamp": 1447847134,
    "token": null
}
```