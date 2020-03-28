![](https://i.imgur.com/8oNsCrP.png)
---

**Index:**
* [/signutils rank](https://github.com/RockinChaos/SignUtils/wiki/Commands#signutils-rank)

<p align="center">
Permissions <b>with</b> a check mark are enabled for all players by default.
</p>

---
#### `/signutils`
**Description**:  
Shows the plugin information, specific version, and author including a redirect to the help menu.

**Permission(s)**:
* - [x] `signutils.use`

**Example(s)**:  
```
/su
/signutils
```
---
#### `/signutils help`
**Description**:  
Displays a page of the available help menu showing the available commands.

**Permission(s)**:
* - [x] `signutils.use`

**Argument(s)**:
* `<page>` - The page you want to view, currently there are nine pages.

**Example(s)**:  
```
/signutils help 2
```
---
#### `/signutils reload`
**Description**:  
Reloads all plugin configuration files and caches any new data.

**Permission(s)**:
* - [ ] `signutils.reload`

**Example(s)**:  
```
/signutils reload
```
---
#### `/signutils updates`
**Description**:  
Checks for any available updates for the plugin.

**Permission(s)**:
* - [ ] `signutils.updates`

**Example(s)**:  
```
/signutils updates
```
---
#### `/signutils autoupdate`
**Description**:  
Forces the plugin to update to the latest version if a new version is found, a server restart will be required for changes to take effect.

**Permission(s)**:
* - [ ] `signutils.autoupdate`

**Example(s)**:  
```
/signutils autoupdate
```
---
#### `/signutils rank`
**Description**: 
Sends the executor the specified player's rank information.

**Permission(s)**:
* - [ ] `signutils.get`
* - [ ] `signutils.get.others`

**Argument(s)**:
* `<player>` - The player's rank information you want to view.

**Example(s)**:  
```
/signutils rank
/signutils rank RockinChaos
```