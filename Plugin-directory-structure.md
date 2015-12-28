## Example structure

```
plugins\
    PluginName\
        config\
            pluginName.yml
            commandDescription.yml
            database.yml
            buttons.yml
        database\
            PluginName.db
        nbt\
            button-confirm.yml
            gui-icon-close.yml
```

## Description

Most plugins should follow this structure. Any differences from this standard will be noted in plugin's own Wiki.  
Some elements in the above example are optional, and might not be present in each plugin. In general, if something is not required it should not even generate.

### Config subfolder

This folder contains config files that dictate how the plugin behaves, what values are used for any configurable behaviour.  
Additionaly, you should find any player-facing messages here, so you can configure them to your liking. (colors, language, etc.)

* `pluginName.yml` - usually called almost the same as the plugin. Main configuration file. Here you should find, for example, a setting to disable a part of a plugin. Also, you can modify the layout of outgoing messages, such as `help` menu, error messages (in case of lacking permissions, wrong caller, etc.).

* `commandDescription.yml` - here you can change the description for each command. It is used by the `help` menu of a plugin.

* `buttons.yml` - this config contains a list of button specification, that might be used by any in-game messages (basically `tellraw` functionality, but more convinient) click HERE for more info.

* `database.yml` - database settings. Plugins support SQLite and MySQL. Here you can choose which one the plugin will be using. Currently there is no support for migrating from one database to another. This file is optional. Some plugins might not require a database.

* There might be other config files in this folder. Sometimes it makes sense to extract a section of settings into separate file, for clarity. Any additional config files will be described per-plugin, in appropriate Wiki.

### Database subfolder

This folder will hold the SQLite database file, if plugin operates in SQLite database mode. If plugin doesn't require a database at all, the folder won't be created.

* `PluginName.db` - database file. Will not be created if plugin operates in MySQL mode from the start.

### Nbt subfolder

This folder holds yml files that represent the NBT structure. They are mostly used to store item custom data, eg. custom display name with colors and placeholders, lore, enchantments, flags, etc. In depth explanation of this feature can be found HERE.