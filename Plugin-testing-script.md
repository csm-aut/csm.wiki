For plugin development and testing there is a python script tool available.
The list of supported commands:

    ./plugin_tester.py --help
    Usage: plugin_tester.py [OPTIONS] COMMAND [ARGS]...
    
      This script allows maintaining and executing the plugins.
    
    Options:
      --help  Show this message and exit.

    Commands:
      list  List plugins
      run   Run plugin


Options for command **list**:

    ./plugin_tester.py list --help
    Usage: plugin_tester.py list [OPTIONS]
    
      List all the plugins available.
    
    Options:
      --platform [ASR9K|NCS6K|CRS]    Supported platform.
      --phase [Pre-Upgrade|Add|Pre-Activate|Activate|Commit|Deactivate|Remove|Post-Upgrade]
                                      Supported phase.
      --detail                        Display detailed information about each
                                      plugin.
      --help                          Show this message and exit.`

Options for command **run**:

    ./plugin_tester.py run --help
    Usage: plugin_tester.py run [OPTIONS] PLUGIN_NAME
    
      Run specific plugin on the device.
    
    Options:
      --url URL                       The connection url to the host (i.e.
                                      telnet://user:pass@hostname). The --url
                                      option can be repeated to define multiple
                                      jumphost urls.  [required]
      --phase [Pre-Upgrade|Add|Pre-Activate|Activate|Commit|Deactivate|Remove|Post-Upgrade]
                                      An install phase to run the plugin for.
                                      [required]
      --cmd TEXT                      The command to be passed to the plugin in
      --log_dir PATH                  An install phase to run the plugin for. If
                                      not path specified then default /tmp
                                      directory is used.
      --package TEXT                  Package for install operations. This package
                                      option can be repeated to provide multiple
                                      packages.
      --repository_url TEXT           The package repository URL. (i.e.
                                      tftp://server/dir
      --help                          Show this message and exit.


Here is the example of listing all available plugins for ASR9K platform:

    ./plugin_tester.py list --detail --platform=ASR9K
    Plugins for platform: ASR9K
	Number of plugins: 14

	Name: Config Backup
	Platforms: ASR9K, NCS6K, CRS
	Phases: Pre-Upgrade, Post-Upgrade
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/cfg_backup
	Author: Klaudiusz Staniek
	Version: 1.0
	Description: This plugin captures device configuration and stores in the log directory.

	Name: Failed Config Check
	Platforms: ASR9K
	Phases: Post-Upgrade
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/cfg_failed_startup_check
	Author: Klaudiusz Staniek
	Version: 1.0
	Description: This plugin checks if there was no failed configuration during startup.

	Name: ISIS Neighbor Check
	Platforms: ASR9K, NCS6K
	Phases: Pre-Upgrade, Post-Upgrade
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/check_isis_neighbors
	Author: Klaudiusz Staniek
	Version: 1.0
	Description: This plugin checks the number of ISIS neighbors before and after up upgrade.

	Name: Custom Command Capture
	Platforms: ASR9K, NCS6K
	Phases: Pre-Upgrade, Post-Upgrade
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/cmd_capture
	Author: Klaudiusz Staniek
	Version: 1.0
	Description: This plugin captures the custom commands on the device and stores in the log directory.

	Name: Disk Space Check
	Platforms: ASR9K
	Phases: Upgrade
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/disk_space_check
	Author: Prasad S R
	Version: 1.0
	Description: This plugin checks if filesystem is read/write and there is enough space on filesystem.

	Name: Error, Traceback, Crash Check
	Platforms: ASR9K
	Phases: Post-Upgrade
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/err_core_check
	Author: Prasad S R, Klaudiusz Staniek
	Version: 1.0
	Description: This plugin checks post upgrade log against any errors, tracebacks of crashinfos.

	Name: Install Activate
	Platforms: ASR9K
	Phases: Activate
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/install_activate
	Author: Suryakant Kewat, Klaudiusz Staniek
	Version: 1.0
	Description: This plugin activates packages in the system. May cause device reload.

	Name: Install Add
	Platforms: ASR9K
	Phases: Add
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/install_add
	Author: Suryakant Kewat, Klaudius Staniek
	Version: 1.0
	Description: This plugin copies packages to device and adds it to the system.

	Name: Install Commit
	Platforms: ASR9K
	Phases: Commit
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/install_commit
	Author: Prasad S R, Klaudiusz Staniek
	Version: 1.0
	Description: This plugin commits the activate packages on the system.

	Name: Install Deactivate
	Platforms: ASR9K
	Phases: Deactivate
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/install_deactivate
	Author: Suryakant Kewat, Klaudiusz Staniek
	Version: 1.0
	Description: This plugin deactivates packages on the system. This may cause device reload.

	Name: Install Remove
	Platforms: ASR9K
	Phases: Remove
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/install_remove
	Author: Suryakant Kewat, Klaudiusz Staniek
	Version: 1.0
	Description: This plugin removes packages from the system.

	Name: Repository Reachability Check
	Platforms: ASR9K
	Phases: Pre-Upgrade
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/ping_test
	Author: Klaudiusz Staniek
	Version: 1.0
	Description: This plugin checks repository reachability from the device.

	Name: Node Redundancy Check
	Platforms: ASR9K
	Phases: Pre-Upgrade
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/redundancy_check
	Author: Klaudiusz Staniek
	Version: 1.0
	Description: This plugin checks the status of all nodes before upgrade.

	Name: Node Status Check
	Platforms: ASR9K
	Phases: Pre-Upgrade, Post-Upgrade
	Module: /Users/klstanie/PycharmProjects/github.com/kstaniek/csm/csmserver/horizon/plugins/node_status/asr9k/node_status
	Author: Klaudiusz Staniek
	Version: 1.0
	Description: This plugin checks if all nodes are in valid state for upgrade.

Example of plugin execution:

    ./plugin_tester.py run --url=telnet://cisco:cisco@172.28.98.4 --phase=Pre-Upgrade "Custom Command Capture" --cmd="show running"
    [CSM Status] Device Discovery Pending
    [CSM Status] Platform detected: ASR9K
    [CSM Status] Device Connection Pending
    [CSM Status] Device Connected Successfully
    [CSM Status] Number of plugins: 1
    [CSM Status] Plugins to be launched: Custom Command Capture
    [CSM Status] Launching Custom Command Capture Plugin
    [CSM Status] Output of 'show running' command saved to show-running.PRE-UPGRADE.txt
    [CSM Status] Finished Custom Command Capture Plugin

     Plugin execution finished.

    Log files dir: /tmp
     /tmp/session.log - device session log
     /tmp/plugins.log - plugin execution log
     /tmp/condoor.log - device connection debug log