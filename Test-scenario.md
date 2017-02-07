This page includes the test scenarios for MQTT JMeter plugin.

# Test execution records
## 7th, Feb, 2017
### Test environment
JMeter 3.1
Mac OS 10.12.2
EMQ server
...
### Bugs found
...


# Pre-steps - Install JMeter MQTT plugin
1. Follow [install instruction](https://github.com/emqtt/mqtt-jmeter) to install the MQTT JMeter plugin.
2. Install a MQTT server. In below test, EMQ is used. Follow [EMQ install instruction](https://github.com/emqtt/emqttd) to install EMQ.

# Connection sampler
## TCP connection scenario 1: successful TCP connection
* Open JMeter, and create a threadgroup, and rename it to 'MQTT connections', then add a 'MQTT Connection Sampler' under 'MQTT connections'. 
* In "Server name or IP", input the MQTT server address that installed in pre-steps.  
* In "Port number", input the port number that used by MQTT server.
* In "Keep alive(s)", input 20, which means that the ping packet will be sent every 20 sec.
* In "Connection keep time(s)", input 60, which means that the connection will keep 1 minute after connected successfully.
* Keep rests of controls unchanged.
* Right click thread group 'MQTT connections', then add 'View Results Tree', save the test script.
* Click 'Run' button in toolbar, make sure no exceptions are found in JMeter log.
* Open EMQ server admin console, make sure, 1) The connection was created successfully. 2) After 20 seconds, a ping packet should be found. 3) The connection keeps 1 minutes, and a disconnect packet should be found.

## TCP connection scenario 2: successful TCP connection with user authentication
* Change the EMQ configuration to add user authentication, and restart EMQ server.
* Open the last test scenario, and change 'User name' and 'Password' value to configurations in previous step.
* Run the test and validate as last scenario.
* Disable EMQ configuration not to use the user authentication.


# Pub sampler

# Sub sampler