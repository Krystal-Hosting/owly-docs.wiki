The primary input method for Owly is MQTT. It is a lightweight TCP protocol which allows multiple devices to publish and subscribe to data streams (topics). Authentication is handled by input users.

## MQTT Endpoint
* **Server:** mqtt.owly.uk
* **Port:** 1883 (8883 SSL)
* **Username:** Input user username
* **Password:** Input user password

## Allowed topics
You are permitted to publish to **any topic** so long as it is prefixed with a device username that is in your Owly account and assigned to the input user you are connecting with.

**Important:** You are currently only provided with one input user, and it has access to every device in your account.

For example, if your devices username is *75d3f03dcd22a92d* you can publish **and** subscribe to any topic prefixed with 75d3f03dcd22a92d:
* 75d3f03dcd22a92d/_home/office_
* 75d3f03dcd22a92d/_home/office/light_
* 75d3f03dcd22a92d/_home/lounge/temp_
* 75d3f03dcd22a92d/_car_
* 75d3f03dcd22a92d/_car/speed_