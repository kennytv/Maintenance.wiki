## Using PlaceholderAPI placeholders
As a few people asked me to create some PAPI placeholders, I wrote this addon.
If you are running Maintenance on BungeeCord (other platforms are not supported), you can use the addon to be able to use maintenance placeholders on your Spigot servers.

The addon sends all necessary information from the Bungee to the Spigot servers, that need them.
After that, the addon creates the placeholders on those Spigot servers and they can be used.

## Installation
Step 0.1: Make sure the [main Maintenance plugin](https://hangar.papermc.io/kennytv/Maintenance) is on your proxy (Velocity/Bungee), NOT on your backend servers.\
Step 0.2: Stop your proxy and backend servers you want placeholders on.\
Step 1: Put the **addon jar** into the plugin folder of **both your proxy and the backend servers**.\
Step 2: Start the proxy and backend servers again.\
Step 3: Join and see if it worked with `/papi parse null %maintenance_status%`.

After the first start with the addon on the Bungee, an `addon.yml` file will be created in the MaintenanceBungee directory.
In there, you can change the messages the placeholders should display.

## Placeholders
Currently available are:
* `%maintenance_status%` to display the maintenance status of your proxy
* `%maintenance_server_<server>%` to display the maintenance status of a specific proxied server, where `<server>` should be replaced with the name of the server to check

## Download and updates
To download the latest version of the addon, click **[here](https://hangar.papermc.io/kennytv/MaintenanceAddon)**.
The addon does not have an autoupdater, which means you will only be notified in the following ways:
* On its [Hangar page](https://hangar.papermc.io/kennytv/MaintenanceAddon)
* Announcements on the [Discord server](https://discord.gg/vGCUzHq)
* Notes in updates of the actual Maintenance plugin