### Important
To use this feature, Topic must be a single word, ex. _sonoff_ and not a compound topic, ex. _bathroom/sonoff_.
If you want/use granular, specific topics, add that to FullTopic instead.

MQTT "+" wildcard is supported (and only this one)

***

TDM automatically discovers Tasmota devices which follow these [FullTopic](https://github.com/arendst/Sonoff-Tasmota/wiki/MQTT#mqtt-topic-definition)s:

Tasmota default

    %prefix%/%topic%/

Tasmota with [SetOption19](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#SetOption19) enabled for HomeAssistant auto-discovery

    %topic%/%prefix%/

The FullTopic pattern affects how the LWT topic is constructed and this in turn affects the autodiscovery process. Since TDM doesn't have the option to manually add devices (because it doesn't have to), to make sure that your devices with custom FullTopics are discovered, you must add these FullTopics to config. You can do it using the dialog found in _MQTT -> Autodiscovery patterns_ menu.

![image](https://user-images.githubusercontent.com/11555742/66068869-aa5de200-e54e-11e9-9c82-fe1da4325c4f.png)

As the message says, the two default FullTopics are included, so you only need to add your customized ones.

There are two way to do that:

- if you want to support every custom fulltopic, you can simply replace the changing part in your fulltopic with `+`.

For example, if you have devices with `bedroom/%prefix%/%topic%/`, `garage/%prefix%/%topic%/` and `kitchen/%prefix%/%topic%/`, 
just add `+/%prefix%/%topic%/` in the dialog.

- if you need granular control, you need to specifically add every pattern you want to listen for.

To make sure they are added correctly, simply copy and paste the _entire_ FullTopic from your device config, found in WebUI in Configuration -> Configure MQTT, right by the Save button:

![image](https://user-images.githubusercontent.com/11555742/66069161-193b3b00-e54f-11e9-8ed6-f5ee28dd5ece.png)

After adding your custom FullTopics, reconnect to broker via _MQTT_ menu in TDM, or simply restart the application.