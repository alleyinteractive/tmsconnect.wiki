## Install

The plugin can be installed by either

* [Downloading the latest release](https://github.com/alleyinteractive/tmsconnect/archive/master.zip) and uploading it via the WordPress Plugins dashboard.
* Cloning the repository to your `plugins` folder.
* Adding the repository as a submodule in your own repository (ensuring it is initialized into the `plugins` folder).

## Configuration

Once activated, the plugin will provide a settings page under the **TMS Objects** > **Sync TMS Objects** menu.

![](https://user-images.githubusercontent.com/329077/59393252-01d60900-8d38-11e9-857f-f893df83075c.png)

**Database** connection details should point to a valid TMS database (or preferably a *copy/export* of your TMS database).

**Image Delivery System URL** defines *where* object images can be loaded from (assuming you are using a CDN service).

**Migrate TMS Data** defined which TMS objects should be synchronized

**Enable auto-synchronization** tells WordPress to run a sync automatically via wp-cron.

## Synchronize

The most reliable method of synchronization is via the custom [WP CLI commands](CLI Commands) that are included with the plugin.