# Installation

## Before Installation
If you encounter any problems enabling or running the plugin please make sure to:
- use the latest version of the plugin.
- use the latest Spigot or Paper MC version of a Minecraft version the plugin supports.
 
The currently supported versions are always updated on the [plugin page on Spigot](https://www.spigotmc.org/resources/phantomspawncontrol-1-13-x-1-15-x.71538/). 

**Please do only report bugs if you made sure to follow these steps first!**

Also please note that the plugin uses [bstats](https://bstats.org/) to collect some data like a global server count. It really motivates to see my plugin is actually used so I would like you to not deactivate it. However if you really wish to you can do it via the _bstats_ folder which is created during installation process within your server's plugins folder.

## Installation
Just put the jar file into your server's plugins folder and start your server. After the plugin was loaded by the server it will create a folder called _phantomspawncontrol_ within the plugins folder. In there you should at least find the _config.yml_. All other files will be generated after reloading the plugin or stopping the server.

**Important Information:** 
- Java 11 or higher is required to run the plugin since v4.7.0.
- Do not delete the new created scoreboard objective called _PLUGIN_PSC_.
- Reloading should be supported but nevertheless it is never a good idea to reload your server.

### Debug Mode
The plugin has an integrated debug mode. It is not only designed to help me developing but also to help you find for example why you get no phantom spawns. 

To enable debug mode add "debug: true" to the configuration file. It has to be on the top level (i. e. same level as _phantom_spawn_)



