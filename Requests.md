# Request example

Example 1, security:
```json
{
  "clientId" : "13",
  "command" : "security ecrypt2lvl 192.168.0.102",
  "responseAddress" : "http://192.168.56.101:8008/jobFinished",
  "processors" : [
    "XmlToJsonConverter", 
    "security.TlsCiphersuitesFilter",
    "security.TlsEcrypt2Level"
  ],
  "adapter" : "adapters.EventHubAdapter"
}
```

Example 2, availability:
```json
{
  "clientId" : "13",
  "command" : "availability http://www.google.com",
  "responseAddress" : "http://192.168.56.101:8008/jobFinished",
  "processors" : [
    "availability.HttpStatusCodeFilter"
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
        "url": "http://www.google.com",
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