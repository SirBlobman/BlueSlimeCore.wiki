If your plugin is uploaded to SpigotMC, you can use BlueSlimeCore to check for newer versions.

### 1. Find your resource identifier.

To find your resource identifier number, first navigate to the overview page for your plugin on SpigotMC.
We will use [CombatLogX](https://www.spigotmc.org/resources/combatlogx.31689) as an example.
Once the page has loaded, review the address URL for your plugin. You will notice the name of your plugin, then a period, then some numbers.
The numbers are your resource identifier. In our example, the resource identifier for CombatLogX is `31689`.

### 2. Create a method to register your plugin with the update checker.

Add the following code to your main plugin class. Your main class is the java file that `extends JavaPlugin`.

```java
import com.github.sirblobman.api.core.CorePlugin;
import com.github.sirblobman.api.update.UpdateManager;

@Override
public void onEnable() {
    // Your other plugin code....

    registerUpdateChecker();
}

private void registerUpdateChecker() {
    long resourceId = 31689; // Replace this number with your plugin's identifier.
    CorePlugin corePlugin = JavaPlugin.getPlugin(CorePlugin.class);
    UpdateManager updateManager = corePlugin.getUpdateManager();
    updateManager.addResource(this, resourceId);
}
```

### 3. Finished

BlueSlimeCore will now check for updates when a server using your plugin is started up. Here is an example output log.
Server owners can disable the update checker by setting `update-checker: false` in the BlueSlimeCore <u>config.yml</u> file.

```log
[BlueSlimeCore] [Update Checker] A possible update was found for plugin 'CombatLogX'.
[BlueSlimeCore] [Update Checker] Current Version: 11.1.0.2.915
[BlueSlimeCore] [Update Checker] New Version: 11.1.0.3.929
[BlueSlimeCore] [Update Checker] Download Link: https://www.spigotmc.org/resources/31689/
```