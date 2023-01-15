## General info
As I don't think it is really necessary, I currently don't have an actual maven repo set up.
Nonetheless, you can hook into the plugin and use its given API methods, if you really need to.

## Using Maintenance as a dependency
You more or less have two possibilities hooking into Maintenance - both of them aren't the nicest, since I don't have published builds to any Maven repositories.

### Adding it to the project's libraries
You can simply download the plugin jar and add it to your project's library (this works slightly differently for different IDE, but a quick google search should reveal that).

### Installing it with a shell to maven
Create a new file on your computer named `installAPI.sh`, open it with notepad (or any other text editor) and paste the [text found here](https://gist.github.com/kennytv/9edff4b306164ab5c1956b8b2f216d6a).

After saving and executing it (e.g. with Git Bash), the API will automatically be installed to your local maven repository when executing the shell.

Now you can add it to your maven project by including this in your pom:
```xml
<dependencies>
    <dependency>
        <groupId>eu.kennytv.maintenance</groupId>
        <artifactId>maintenance-api</artifactId>
        <version>4.0.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```
OR, if you need the proxy extensions;
```xml
<dependencies>
    <dependency>
        <groupId>eu.kennytv.maintenance</groupId>
        <artifactId>maintenance-api-proxy</artifactId>
        <version>4.0.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

---
## Getting an API instance
You can either get the api instance through the server's pluginmanager or through a quicker util.
Depending on what platform you are on, you can get it by using one of the following utility class:
```java
MaintenanceProxy api = (MaintenanceProxy ) MaintenanceProvider.get();
Maintenance api = MaintenanceProvider.get();
```

---
## API usage
As I said, there's no maven repo, just as there is no JavaDoc page.
You can find documentation in the [api section of the source](https://github.com/kennytv/Maintenance/tree/master/maintenance-api/src/main/java/eu/kennytv/maintenance/api).

An example of how to use some of its methods could be the following:
```java
package eu.kennytv.fantasticplugin;

import eu.kennytv.maintenance.api.Maintenance;
import eu.kennytv.maintenance.api.MaintenanceProvider;
import eu.kennytv.maintenance.api.proxy.MaintenanceProxy;
import eu.kennytv.maintenance.api.proxy.Server;

import java.util.Map;
import java.util.UUID;

public class SuperFantasticClass {

    public void doAwesomeStuff() {
        Maintenance api = MaintenanceProvider.get();
        if (!api.isMaintenance() && !api.isTaskRunning()) {
            api.setMaintenance(true);
            System.out.println("No task was running, enabled maintenance mode!");
        }
    }

    public void doEvenAwesomerStuff() {
        Maintenance api = MaintenanceProvider.get();
        boolean added = api.getSettings().addWhitelistedPlayer(UUID.fromString("a8179ff3-c201-4a75-bdaa-9d14aca6f83f"), "KennyTV");
        if (!added) {
            System.out.println("The player already is in the maintenance whitelist!");
            return;
        }

        for (Map.Entry<UUID, String> entry : api.getSettings().getWhitelistedPlayers().entrySet()) {
            System.out.println("uuid: " + entry.getKey().toString());
            System.out.println("name: " + entry.getValue());
        }
    }

    public void doAwesomestestStuff() {
        MaintenanceProxy api = (MaintenanceProxy) MaintenanceProvider.get();
        Server lobby = api.getServer("Lobby1");
        if (!api.isMaintenance(lobby)) {
            // The 'changed' boolean obviously always be true, see the check one line above.
            boolean changed = api.setMaintenanceToServer(lobby, true);
            if (changed) {
                System.out.println("Maintenance on Lobby1 has been enabled!");
            }
        }
    }
}
```
## Maintenance events
To listen to Maintenance events, use the EventManager you can get through Maintenance API, like so:
```java
    public void registerListeners() {
        MaintenanceProvider.get().getEventManager().registerListener(new MaintenanceChangedListener(), MaintenanceChangedEvent.class);
    }
    
    public static final class MaintenanceChangedListener extends EventListener<MaintenanceChangedEvent> {
        @Override
        public void onEvent(MaintenanceChangedEvent event) {
            // do something
        }
    }
```