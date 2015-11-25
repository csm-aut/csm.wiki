Plugins are the key elements of CSM Server providing extremely flexible way of controlling the software operations.
Each plugin can be launched during the following predefined software installation phases:

 * Install Pre-Upgrade
 * Install Add
 * Install Activate
 * Install Deactivate
 * Install Remove
 * Install Post-Upgrade
 * Install Commit

The plugins skeleton class is defined as follows:

```python
class IPlugin(object):

    """
    This is a main Plugin template class providing interface to other plugins
    """
    NAME = "GENERIC"
    DESCRIPTION = "Generic Plugin Template"
    TYPE = "PRE_UPGRADE"
    VERSION = "1.0.0"
    FAMILY = ["ASR9K"]

    @staticmethod
    def save_to_file(data, outfile):
        with open(outfile, "w") as f:
            f.write(data)
        return

    @staticmethod
    def start(manger, device, *args, **kwargs):
        """
        Start the plugin
        Must be overridden by the plugin class child implementation
        """
        raise NotImplementedError

    @property
    def description(self):
        return (self.DESCRIPTION[:35] + '..') if len(self.DESCRIPTION) > 37 else self.DESCRIPTION
```

Each plugin class must implement the `start` method and must inherit from `IPlugin` class.

The plugin has several attributes that must be overwritten by the specific values:
  * `NAME` - This is a internal plugin name and must be unique.
  * `DESCRIPTION` - This is a plugin description used in logging and status reporting. 
  * `TYPE` - String representing one of the predefined types determining the installation phase when the plugin is being launched:
    * `PRE_UPGRADE` - Plugin is executed during Pre-Upgrade phase.
    * `UPGRADE` - Plugin will be executed during Install Activate phase.
    * `ADD` - Plugin is executed during Install Add phase.
    * `REMOVE` - Plugin is executed during Install Remove phase.
    * `DEACTIVATE` - Plugin is executed during Install Deactivate phase.
    * `POST_UPGRADE` - Plugin is executed during Post-Upgrade phase;
    * `PRE_UPGRADE_AND_POST_UPGRADE` - Plugin is executed during Pre-Upgrade and Post-Upgrade phases.
    * `COMMIT` - Plugin is executed during Install Commit phase.
  * `VERSION` - Plugin version for informational purposes only and version tracking
  * `FAMILY` - Currently only `ASR9K` is defined and supported

The plugin provides the helper method simplifying the any output file to be stored in the CSM Server Job specific directory for the further reference and post install checking. This method will be depreciated.


