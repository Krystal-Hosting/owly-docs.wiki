## Where to publish and subscribe
You are permitted to publish to **any topic** so long as it is prefixed with a device username that is in your Owly account and assigned to the input user you are connecting with.

**Important:** You are currently only provided with one input user, and it has access to every device in your account.

For example, if your devices username is *75d3f03dcd22a92d* you can publish **and** subscribe to any topic prefixed with 75d3f03dcd22a92d:
* 75d3f03dcd22a92d/_home/office_
* 75d3f03dcd22a92d/_home/office/light_
* 75d3f03dcd22a92d/_home/lounge/temp_
* 75d3f03dcd22a92d/_car_
* 75d3f03dcd22a92d/_car/speed_

## Monitoring a topic
To monitor a topic, you must create it in Owly. You are free to use Owly as an MQTT broker, but creating a topic will allow Owly to monitor your data and record a history of it. As soon as you create a topic, Owly will subscribe to it, and show you the data instantly in your dashboard.

Owly will also record the data, so you can view the last time the topic was active and what data was received.