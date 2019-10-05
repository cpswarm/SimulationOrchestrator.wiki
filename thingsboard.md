To monitor with a [Thingsboard](thingsboard) dashboard an optimization process, the first step to do is to install the IoT Gateway following [this guide](https://thingsboard.io/docs/iot-gateway/getting-started/). 

Then you need to configure the file /var/tb-gateway/conf/mqtt-config.json, to connect the tb-gateway to the MQTT broker where you the managers publish their updates and to indicate what MQTT topics should be monitored, following [this guide](https://thingsboard.io/docs/iot-gateway/mqtt/).

Once you have done these configuration steps, every time you start a new optimization process, you can see in the list of the device a new device, as shown in next figure

![Thingsboard devices](https://user-images.githubusercontent.com/1467335/66257122-6d376100-e795-11e9-87e5-2dd78b67cc03.jpg)

Click on the last device of the list, in the new window, select the "Latest Telemetry" tab, then sekect all the parameters that you want to monitor in the dashboard, like in the next figure:

![Data selection](https://user-images.githubusercontent.com/1467335/66257227-84c31980-e796-11e9-9bb7-129093683728.jpg)

Then click on "Show on widget". This will open a new popup where you have to select the type of chart, in this case the most suitable is "Timeseries - Flot", to select this: before in the dropdown menu selects "Chart" and then clich the third point under the chart, as shown in the next figure:

![Chart selection](https://user-images.githubusercontent.com/1467335/66257288-71fd1480-e797-11e9-9464-a444f333e11e.jpg)

Then click on "Add to dashboard". In the new popup select one dashboard where you want to add the widget or create a new one and finally check "Open dashboard", like in the next figure:

![dashboard](https://user-images.githubusercontent.com/1467335/66257380-ad4c1300-e798-11e9-81b3-93b2f7b44656.jpg)

At this point, you can see the values in the chart, both monitoring real-time and history data, clicking on the current interval and then selecting the desired interval, as shown in the next figure:

![interval selection](https://user-images.githubusercontent.com/1467335/66257435-9ce86800-e799-11e9-98ff-012e1b04f8b7.jpg)

The obtained chart should be somthing the one showed in next figure:

![Annotation 2019-10-05 175600](https://user-images.githubusercontent.com/1467335/66257446-c1dcdb00-e799-11e9-813c-05eb33a220d9.jpg)
