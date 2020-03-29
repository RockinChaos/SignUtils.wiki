![](https://i.imgur.com/8oNsCrP.png)
---

<p align="center">
This is a quick overview of the <a href="https://github.com/RockinChaos/SignUtils/blob/master/files/locale/en-lang.yml">default lang.yml configuration</a>.
</p>

<p align="center">
This is the same for all different types of language version. The available languages are <a href="https://github.com/RockinChaos/SignUtils/blob/master/files/locales/en-lang.yml">English</a>
</p>

<p align="center">
If you don't want a message to be sent, fully <b>remove</b> it from below or make it blank. The information below will be listed without any message text so you can be shown exactly what each identifier means.
</p>

---

#### en-Version: 1
> This should NEVER be touched, modifying this will cause the en-lang.yml file to break and regenerate.


#### Prefix: '&7[&5SignUtils&7]'
> This is the prefix that will be sent at the beginning of every single message sent in the language file.

## Commands
> These messages are specific to the plugin commands.

## Default
> These are general messages sent from various command actions.

#### unknownCommand
> This is the message sent when the executing user did not send a proper plugin command, meaning the command does not exist.

#### noPermission
> This is the message sent when the executing user is lacking the proper permissions for the plugin command.

#### configReload
> This is the message sent when the plugin configuration files are successfully reloaded.

#### notPlayer
> This is the message that is sent when the executor is not a player, which means this command is not available for the console window.

#### targetNotFound
> This is the message sent when the `%targetplayer%` does not exist or was misspelled.
---

## Updates
> These messages are sent in relation to the `/signutils updates` command.
---
#### checking
> This is the message sent to the console window to log the `%player%` that requested to check for plugin updates.

#### forcing
> This is the message sent to the console window to log the `%player%` that requested to force update the plugin.
---

## Signs
> These messages are sent in relation to creating and using utility signs.
---

## Default
> These are general messages sent from various utility actions.
---

#### signCreated
> This is the message sent to the `%player%` when they have successfully created a utility sign.

#### noPermission
> This is the message sent to the `%player%`when they lack the permissions to create the specified utility sign.

#### missingDependency
> This is the message sent to the `%player%` when the server does not have the %dependency% for the utility sign the `%player%` is trying to create.
---

## Rank
> These are messages specific to rank utility signs.
---

#### signLine
> This is the first line of text that should be entered into the sign the `%player%` is trying to create.
> Changing this means you will have to enter this line of text (Excluding Color Codes) on the first line of the sign to create the rank utility sign.

#### playerLine
> This is the first message sent to the `%player%` when they interact with the rank utility sign.
> Lets the executor know the exact player name of the displayed group(s).

#### groupSizeLine
> This is the second message sent to the `%player%` when they interact with the rank utility sign.
> Lets the player know the number of group(s) that the specified player is involved in.

#### groupListLine
> This is the third message sent to the `%player%` when they interact with the rank utility sign.
> Lets the player know the exact group(s) names that the specified player is involved in.