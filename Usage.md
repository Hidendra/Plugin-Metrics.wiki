There are two versions of MCStats / Plugin Metrics to choose from that you can add to your plugin:

1. **Metrics**: The fully featured version of the service. It supports custom data and custom graphs and is required if you want to submit your own numerical data.
2. **MetricsLite**: A basic, "lite" version of Metrics. This version is unable to submit your own custom data. This can be later swapped with the fully featured Metrics class if you so choose to want to use it instead.

#### Automatic (Maven shading)

1. Add the repository

        <repositories>
            ...
            <repository>
                <id>Plugin Metrics</id>
                <url>http://repo.mcstats.org/content/repositories/public</url>
            </repository>
        </repositories>

2. Add the version of metrics you want. The artifact **metrics-lite** is for the lite version, **metrics** non-lite. Replace **MOD** with the mod you are using (bukkit, forge, spout)

        <dependencies>
            ...
            <dependency>
                <groupId>org.mcstats.MOD</groupId>
                <artifactId>metrics</artifactId>
                <version>R6</version>
                <scope>compile</scope>
            </dependency>
        </dependencies>

3. Ensure you are shading the metrics dependency. If it isn't shaded correctly it will be fairly obvious when you try to test so this should be easy to figure out ;)

#### Manual management (adding the class to your source)

Download one of the classes from the [mods](https://github.com/Hidendra/Plugin-Metrics/tree/master/mods) folder and place it into your plugin; preferably into your own package, so as to guarantee no conflicts with other plugins. If you are using Bukkit, choose that folder and then select metrics or metrics-lite. If you are using a different mod then select appropriately.

### Adding Metrics to your code

As for basic usage, submitting data is extremely simple and can be done by adding something similar to the following to your `onEnable()` method. This only needs to be called once:

    try {
        Metrics metrics = new Metrics(this);
        metrics.start();
    } catch (IOException e) {
        // Failed to submit the stats :-(
    }

**Note:** If you chose to use metrics lite, use the class `MetricsLite` in place of `Metrics`

### Plugin not showing up on http://mcstats.org?

Ensure the following:

1. Your plugin is compiling and building correctly with zero errors
2. In `config/PluginMetrics/config.yml` ensure `opt-out` is set to **false**
3. If there is a firewall preventing outbound connections, ensure traffic is allowed to mcstats.org port 80

### What's next?

Most authors will want access to the [[Admin Portal]] so they can edit settings or the author field on the website. **Note that this is not required for stat collection** -- it is simply an extra.

To obtain access:

1. Register at http://mcstats.org/admin/
2. [Add your plugin](http://mcstats.org/admin/add-plugin/)
 * **Note:** Much like DBO, additions must be manually approved by staff (aka Hidendra). Once this is done you will receive an email if you provided one.

## See also

* [[Admin Portal]]
* [[Custom Graphs]]