Testing the client can be done via [Locust](http://locust.io) [script](https://github.com/IrimieBogdan/DistributedMonitoring/tree/master/testing).

The Locust script can be started using: `locust -H <targetAddress:port> -f <Locust script>`

E.g.`locust -H http://localhost:8080 -f ClientRequestTester.py`