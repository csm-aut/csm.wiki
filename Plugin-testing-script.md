For plugin development and testing there is a python script tool available.
The list of supported commands.

    ./plugin_tester.py --help
    Usage: plugin_tester.py [OPTIONS] COMMAND [ARGS]...
    
      This script allows maintaining and executing the plugins.
    
    Options:
      --help  Show this message and exit.

    Commands:
      list  List plugins
      run   Run plugin`


Options for command 'list'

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

Options for command 'run'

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