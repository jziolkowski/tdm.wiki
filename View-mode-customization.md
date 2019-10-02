## View mode customization
TDM provides 5 default views: Home, Health, Firmware, Wifi and MQTT

Currently there is no built-in editor for these (it's planned), but you can modify them to your preferences with minimal effort.

Open file _tdm.cfg_ in a text editor. The file is located in your system user directory:

### Windows:

    C:\Users\<username>\TDM\tdm.cfg

### Linux:

    ~/TDM/tdm.cfg

Section [General] contains a key _views_order_. It is a semi-colon separated list of view names. You can edit, remove or add your own, as long as at least one view is declared.

The columns displayed in each view are declared in [Views] section, using the syntax

    <view name>=<column1>;<column2>;...;<columnN>

**The keys and column names are case-sensitive**.

The column names are exactly the same as these found in payloads of Tasmota commands like [Status](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#Status) or [State](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#State). 

_Pending fix:_ The response to _State_ command contains a sub-dictionary _Wifi_ which currently is "flattened", thus rewriting the value of the PWM command _Channel_ 

Column "FriendlyName" is added internally as the first column.

In case you break something, simply remove _view_order_ key and entire [Views] group; TDM will restore them to defaults.