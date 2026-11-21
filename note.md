Broker: the servetr that receives all msg and forwards them.
Publisher:a client that sends a messages(your sensor)
Subscriber:a client that recives messages (your ingestor)
Topic:the address of the message, like building/room1/sensor-01/telemetry. The / saparates levels.
Wildcards: + matches one level(building/+/sensor-01/telemetry), and # mtches everything below (building/#).
Qos:delivery guarantee. 0 is at most once. 1 is at least once, 2 is exactly once.
Retained message: the broker stores the last message on the toic and gives it to every new subscriber immedietly.  
The last will (a message the broker sends if a client disconnects unexpectedly) we use in Block 3.
+++++++++++++++++++++++++++++++++++++
What is the topic for telemetry? Use building/room1/senseor-01/telemtry, and give each sensor its own room or ID.
What dose the JSON payload contain? It needs sensor_id, temprature, humidity and timestamp.
Why use UTC for the timestamp?(HInt: sensors in diffrent time zones, and daylight saving changes.)
Why dose each sensor use its own MQTT client insteand of one client for all five? (HInt: last will belongs to a connection, and each sensor should be able to fail independently.)

Clean exit (disconnect()): the client sends an MQTT DISCONNECT packet. The broker takes it as “I’m leaving on purpose” and discards the will. It never publishes offline, so the status topic stays at the last retained message, online.
Crash (process killed, network lost, power cut): no DISCONNECT packet arrives. The broker waits for the keepalive time (10 seconds in your code) with no traffic, decides the client is dead, and publishes the will. That is why every sensor shows offline.

in InfluxDB :Goal: every valid MQTT message the ingestor receives is stored in a time-series database.



Grafana:Goal: a live dashboard with temperature and humidity per sensor, plus an alert for temperature spikes.
Grafana runs in Docker, so it needs host.docker.internal, not localhost.
Alert queries use a fixed range (-1m), not the dashboard time picker.
max() catches a one-reading spike, while last() could miss it.
Pending period of 0s, because the spike lasts only one reading.
The DatasourceError state, and how I found the cause.

