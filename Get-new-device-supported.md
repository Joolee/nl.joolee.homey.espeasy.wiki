Most devices won't be that hard to support as long as you can add them to ESP Easy but I do need your help! Of course, I can't own all device types ESP Easy supports so I need some information about your setup:

1. [Configure Homey as controller in your ESP Easy unit.](https://github.com/Joolee/nl.joolee.homey.espeasy/wiki/3.-Configure-Homey-as-controller) (If you haven't done so already
2. Configure your device the way you need it in ESP Easy
3. [Make sure it sends events to Homey](https://github.com/Joolee/nl.joolee.homey.espeasy/wiki/6.-Add-sensor-to-Homey) (Only the " Create or configure your device" part)
4. Wiggle your switch, fry your sensor or do whatever it needs to update it's value so it sends new data to Homey
5. Send me a crash report from the app settings page
6. Send me the contents of the http://&lt;ESP IP&gt;/json file.

Make sure to write down the settings you use and include them with the crash report!

You can submit the crash report ID's by making a [new issue on Github](/Joolee/nl.joolee.homey.espeasy/issues/new) (preferred) or posting it in the [forum](https://community.athom.com/t/esp-easy/30381). Please don't forget to include the contents of your http://&lt;ESP IP&gt;/json file.