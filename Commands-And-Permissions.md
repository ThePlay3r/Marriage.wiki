# Overview

----
- [Player Commands](#player-commands)
  - [`/marry`](#marry)
  - [`/marry <player>`](#marry-player)
  - [`/marry c <text>`](#marry-c-text)
  - [`/marry help`](#marry-help)
  - [`/marry give`](#marry-give)
  - [`/marry home`](#marry-home)
  - [`/marry sethome`](#marry-sethome)
  - [`/marry seen`](#marry-seen)
  - [`/marry list <page>`](#marry-list)
  - [`/marry pvp`](#marry-pvp)
  - [`/marry tp`](#marry-tp)
  - [`/marry divorce`](#marry-divorce)
  - [`/marry gender <male|female|none>`](#marry-gener-malefemalenone)
  - [`/marry partner <player>`](#marry-partner-player)
  - [`/marry food`](#marry-food)
  - [`/marry xp`](#marry-xp)

- [Admin Commands](#admin-commands)
  - [`/amarry help`](#amarry-help)
  - [`/amarry spy`](#amarry-spy)
  - [`/amarry marry <player> <player>`](#amarry-marry-player-player)
  - [`/amarry unmarry <player>`](#amarry-unmarry-player)
  - [`/amarry sethome <player>`](#amarry-sethome-player)
  - [`/amarry home <player>`](#amarry-home-player)
  - [`/amarry pvp <player>`](#amarry-pvp-player)
  - [`/amarry food <player>`](#amarry-food-player)
  - [`/amarry xp <player>`](#amarry-xp-player)
  - [`/amarry reload`](#amarry-reload)

----
# Player Commands
**Permission**: `marriage.use` (Without this none can be used.)
These commands are intended to be used by players.

----
#### `/marry`
**Permission**: <br> 
marriage.use

**Description**: <br>
Opens an in-game GUI with all the features in it.

**Example**: <br>
`/marry`
----
#### `/marry <player>`
**Permission**: <br> 
marriage.use

**Description**: <br>
Sends/Accepts a marriage request.

**Example**: <br>
`/marry 9hx`

----
#### `/marry c <text>`
**Permission**: <br> 
marriage.chat

**Description**: <br>
Private chat for couples.

**Arguments**:<br>
`<text>` - The message that will be send to both the sender and his partner.

**Example**: <br>
`/marry c Hello, world!`

----
#### `/marry help`
**Permission**: <br> 
marriage.help

**Description**: <br>
Displays the help message for players.

**Example**: <br>
`/marry help`

----
#### `/marry give`
**Permission**: <br> 
marriage.give

**Description**: <br>
Gives held item to partner.

**Example**: <br>
`/marry give`

----
#### `/marry home`
**Permission**: <br> 
marriage.home

**Description**: <br>
Teleports player to Marriage shared home.

**Example**: <br>
`/marry home`

----
#### `/marry sethome`
**Permission**: <br> 
marriage.sethome

**Description**: <br>
Sets the location for Marriage shared home at the location of sender.

**Example**: <br>
`/marry sethome`

----
#### `/marry seen`
**Permission**: <br> 
marriage.seen

**Description**: <br>
Shows the last time partner was online.

**Example**: <br>
`/marry seen`

----
#### `/marry list <page>`
**Permission**: <br> 
marriage.list

**Description**: <br>
Displays the list of online couples.

**Arguments**: <br>
`<page>` - Number of the page you want to see.

**Example**: <br>
`/marry list 1`

----
#### `/marry pvp`
**Permission**: <br> 
marriage.pvp

**Description**: <br>
Toggles PvP between player and his/her partner.

**Example**: <br>
`/marry pvp`

----
#### `/marry divorce`
**Permission**: <br> 
marriage.divorce

**Description**: <br>
Divorces the player and his/her parner.

**Example**: <br>
`/marry divorce`

----
#### `/marry gender <male|female|none>`
**Permission**: <br> 
marriage.gender

**Description**: <br>
Sets the desired gender of player.

**Example**: <br>
`/marry gender male`

----
#### `/marry food`
**Permission**: <br> 
marriage.food
**Description**: <br>
Toggles Food sharing.

**Example**: <br>
`/marry food`

----
#### `/marry xp`
**Permission**: <br> 
marriage.xp
**Description**: <br>
Toggles XP sharing.

**Example**: <br>
`/marry xp`

----
# Admin Commands
**Permission**: `marriage.admin` (Without this none can be used.)
These commands are intended to be used by admins.

----
#### `/amarry help`
**Permission**: <br> 
marriage.admin.help

**Description**: <br>
Displays the help message for admins.

**Example**: <br>
`/amarry help`

----
#### `/amarry spy`
**Permission**: <br> 
marriage.admin.spy

**Description**: <br>
Toggles spying on private messages.

**Example**: <br>
`/amarry spy`

----
#### `/amarry marry <player> <player>`
**Permission**: <br> 
marriage.admin.marry

**Description**: <br>
Forces players to marry each other, with no cost.

**Arguments**: <br>
`<player>` - Online players that will get married.

**Example**: <br>
`/amarry marry 9hx 9hx`

----
#### `/amarry unmarry <player>`
**Permission**: <br> 
marriage.admin.unmarry

**Description**: <br>
Forces player to unmarry, with no cost.

**Arguments**: <br>
`<player>` - Player that will get unmarried.

**Example**: <br>
`/amarry unmarry 9hx`

----
#### `/amarry sethome <player>`
**Permission**: <br> 
marriage.admin.sethome

**Description**: <br>
Sets a Married shared home to sender's location.

**Arguments**: <br>
`<player>` - Player that will get the home set.

**Example**: <br>
`/amarry sethome 9hx`

----
#### `/amarry home <player>`
**Permission**: <br> 
marriage.admin.home

**Description**: <br>
Teleports to player's home.

**Arguments**: <br>
`<player>` - Owner of the home.

**Example**: <br>
`/amarry home 9hx`

----
#### `/amarry pvp <player>`
**Permission**: <br> 
marriage.admin.pvp

**Description**: <br>
Forces player to toggle his PvP.

**Arguments**: <br>
`<player>` - Player that will get the PvP toggled.

**Example**: <br>
`/amarry pvp 9hx`

----
#### `/amarry food <player>`
**Permission**: <br> 
marriage.admin.food

**Description**: <br>
Forces player to toggle his Food.

**Arguments**: <br>
`<player>` - Player that will get the Food sharing toggled.

**Example**: <br>
`/amarry food 9hx`

----
#### `/amarry xp <player>`
**Permission**: <br> 
marriage.admin.xp

**Description**: <br>
Forces player to toggle his XP.

**Arguments**: <br>
`<player>` - Player that will get the XP sharing toggled.

**Example**: <br>
`/amarry xp 9hx`

----
#### `/amarry xp <player>`
**Permission**: <br> 
marriage.admin.reload

**Description**: <br>
Reloads the plugin' configuration.


**Example**: <br>
`/amarry reload`