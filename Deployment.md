The system is easy to deploy and configure and consists of the following structure of directories:

![specs_monitoring_nmap_general](https://docs.google.com/drawings/d/1yeKP034TTmFIXYUR2-kPacGceJ0DPHMnsUJS5d2E6kc/pub?w=1264&h=522)

The following environment variables should be set:
* rabbitHost (on all machines hosting _FrontEnd_, _Scanner_, _Converter_ and _Presenter_ components)
* feRabbitSendQueue (on machines hosting _FrontEnd_ components)
* scRabbitSendQueue (on machines hosting _Scanner_ components)
* scRabbitReceiveQueue (on machines hosting _Scanner_ components)
* coRabbitSendQueue (on machines hosting _Converter_ components)
* coRabbitReceiveQueue (on machines hosting _Converter_ components)
* prRabbitReceiveQueue (on machines hosting _Presenter_ components)
* rabbitUser (on all machines hosting _FrontEnd_, _Scanner_, _Converter_ and _Presenter_ components)
* rabbitPassword (on all machines hosting _FrontEnd_, _Scanner_, _Converter_ and _Presenter_ components)
* mongoHost (on all machines hosting _FrontEnd_, _Scanner_, _Converter_ and _Presenter_ components)
* mongoPort (on all machines hosting _FrontEnd_, _Scanner_, _Converter_ and _Presenter_ components)