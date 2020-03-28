![](https://i.imgur.com/7rOdaq5.png)
---

**Index:**
* [General](https://github.com/RockinChaos/SignUtils/wiki/Config.yml#general) - These are typically general maintenance settings that do not affect functionality.
* [Permissions](https://github.com/RockinChaos/SignUtils/wiki/Config.yml#permissions) - Permissions if enabled, determine whether the permission(s) is/are applied.

<p align="center">
This is a quick overview of the <a href="https://github.com/RockinChaos/SignUtils/blob/master/files/configs/config.yml">default config.yml configuration</a>.
</p>

---

#### config-Version: 1
> This should NEVER be touched, modifying this will cause the config.yml file to break and regenerate.


#### Language: 'English'
> This identifies the language that SignUtils will use as well as the lang file that it will generate.
Currently, the available languages are [English](https://github.com/RockinChaos/SignUtils/blob/master/files/locales/en-lang.yml). However, editing the en-lang.yml can allow you to modify the English language to what you prefer.


## General
> These are typically general maintenance settings that do not affect functionality.

#### CheckForUpdates: true
> Setting this to false will stop SignUtils from checking for updates and notifying you if an update has been found upon starting the server, or reloading the server.


#### Metrics-Logging: true
> This should always be kept true, this simply allows SignUtils to anonymously send data of your server version, most used dependencies, java version, etc. A way to think of this is a statistics page. If you wish to not be included set this to false. This tool will be really useful in allowing me to increase the quality of the SignUtils updates as well as supported Minecraft Versions.
You can see the SignUtils stats page here; https://bstats.org/plugin/bukkit/SignUtils


#### Log-Coloration: true
> Setting this to false will simply make all text output from SignUtils into console be in simple black and white, rather than the magical colors I have chosen.


#### Debugging: false
> Setting this to true may help identify a bug you found when reporting it to the developer, it creates more detailed logs and outputs in the console window for debugging later on.
> It is recommended to keep this false unless you are experiencing issues with SignUtils and need help.


## Permissions
> These permissions if enabled, determine whether the permission(s) is/are applied to certain players.


#### Commands-OP: false
> Setting this to true will require ops to have each commands permissions or signutils.all or signutils.* in order to use each command. Ops will not get each command by default if this is set to true.

> signutils.(reload, updates, autoupdate, create, rank, rank.others) are no longer given to Opped players by default, you will now have to set **Commands-OP** in the config.yml to false to allow ops to get these commands by default (however this is the default selected setting, setting it to true will require ops to be given these permissions).

> Keeping this false will allow ops to execute the following commands by default, without permissions.

> signutils.(reload, updates, autoupdate, create, rank, rank.others).