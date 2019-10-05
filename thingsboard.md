To monitor with a [Thingsboard](thingsboard) dashboard an optimization process, the first step to do is to install the IoT Gateway following [this guide](https://thingsboard.io/docs/iot-gateway/getting-started/). 

Then you need to configure the file /var/tb-gateway/conf/mqtt-config.json, to connect the tb-gateway to the MQTT broker where you the managers publish their updates and to indicate what MQTT topics should be monitored, following [this guide](https://thingsboard.io/docs/iot-gateway/mqtt/).

Once you have done these configuration steps, every time you start a new optimization process, you can see in the list of the device a new device, as shown in next figure

![Thingsboard devices](https://user-images.githubusercontent.com/1467335/66257122-6d376100-e795-11e9-87e5-2dd78b67cc03.jpg)

Click on the last device of the list, in the new window, select the "Latest Telemetry" tab, then sekect all the parameters that you want to monitor in the dashboard, like in the next figure:

![Data selection](https://user-images.githubusercontent.com/1467335/66257227-84c31980-e796-11e9-9bb7-129093683728.jpg)

Then click on "Show on widget". This will open a new popup where you have to select the type of chart, in this case the most suitable is ""

