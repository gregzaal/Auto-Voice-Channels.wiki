The default prefix for all commands is `vc/`, e.g. `vc/create`. You can also @mention the bot instead, like `@Auto Voice Channels create`.

If you change your prefix and then forget what it is, the only way to use the bot again would be to @mention it with the prefix command, e.g. `@Auto Voice Channels prefix vc/`.

To get more info about a particular command, type `vc/help commandname`.


# Common Commands

Here are the most commonly used commands. Further down this page is also a full alphabetical list of [all commands](https://github.com/gregzaal/Auto-Voice-Channels/wiki/Commands#list-of-all-commands).


## [vc/create](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/create)
Create a new [primary](https://github.com/gregzaal/Auto-Voice-Channels/wiki/FAQ#what-are-primary-and-secondary-channels) voice channel.

Primary channels are "button" channels that you click on to create a new secondary channels. The default channel name is "➕ New Session", but you can rename it to whatever you like by right clicking on it and editing it as usual. Discord supports [standard emoji](http://www.unicode.org/emoji/charts/full-emoji-list.html) in voice channel names, but not custom or discord-specific emoji.

The primary channel will be created somewhere near the top of your server, you can move it down to wherever you like. Just **make sure that the bot has permission to create and edit voice channels there.**


## [vc/template](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/template)
Secondary channels that get created with primary channels will be named according to your template. This command lets you change the template. The default template is `## [@@game_name@@]`.

See here for a [full list of available template variables](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/template) that you can use to customize your channel names, including examples.


## [vc/private](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/private)
Make your voice channel private, preventing anyone from joining you directly.

Creates a "⇩ Join (username)" channel above you so people can request to join you. When someone joins that channel, the bot will send you a message asking you to approve/deny/block their request.


## [vc/lock](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/limit) or [vc/limit](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/limit)
Lock or set the user limit of your channel to prevent any more people from being able to join.

These two are actually the same command and function the same way. If you do not add a number at the end (e.g. running `vc/lock`), it will set the user limit to the current number of users in the channel. If you do add a number (e.g. `vc/limit 5`), it will set the limit to that number.

If you want to do this permanently for all secondaries created by the same primary channel, either just edit the user limit of the primary channel itself, or use [vc/defaultlimit](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/defaultlimit).


# List of All Commands

Below is a list of all commands grouped by Setup commands and Usage commands.

If you are using the free public bot, "💳" indicates that the command can only be used by Gold [patrons](https://patreon.com/pixaal). If you're hosting your own bot, all commands can be used.

## Setup Commands

Commands that you'll probably only use a couple times when setting your channels up.

All of these commands can only be used by server staff (people with both *manage channels* and *manage roles* permissions).

* [alias](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/alias) - Set an alias for a game name.
* [aliases](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/aliases) - List all the game name aliases you've set.
* [asip](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/asip) - Assume offline/no-status users are playing the same game.
* [create](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/create) - Create a new primary channel.
* [dcnf](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/dcnf) - Discable "command not found" errors.
* [defaultlimit](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/defaultlimit) - Set the default user limit for secondaries from a certain primary.
* [disable](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/disable) - Disable the bot.
* [ecnf](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/ecnf) - Enable "command not found" errors.
* [enable](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/enable) - Enable the bot (enabled by default).
* [general](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/general)💳 - Set the word to use instead of "General" in channel names.
* [inheritpermissions](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/inheritpermissions) - Set where secondaries get their permissions from (default from their primary).
* [listroles](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/listroles) - List all the roles in your server and their IDs.
* [logging](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/logging)💳 - Configure channel activity logging.
* [prefix](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/prefix) - Set the bot prefix in your server (default `vc/`).
* [removealias](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/removealias) - Remove a game name alias.
* [restrict](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/restrict)💳 - Prevent users without a specific role from using certain commands.
* [restrictions](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/restrictions)💳 - List the command restrictions you've set.
* [servercheck](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/servercheck) - Display info about your server and the channels the bot knows about.
* [showtextchannelsto](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/showtextchannelsto)💳 - Set a role that text channels created by the bot will also be visible to.
* [template](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/template) - Set the name template for secondary channels.
* [textchannelname](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/textchannelname)💳 - Set the name of text channels created by the bot.
* [textchannels](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/textchannels)💳 - Tell the bot to create a private text channel for every secondary voice channel.
* [toggleposition](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/toggleposition) - Toggle whether secondaries are created above or below their primaries.
* [uniquenames](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/uniquenames)💳 - Force names set with [vc/name](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/name) to be unique.

## Usage Commands

Commands that you may use regularly for controlling and modifying the channels you're in.

Most of these commands can be used by everyone in your server. Use the [restrict](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/restrict) command to prevent this if you don't want it.

Commands that modify a voice channel usually require you to be the creator of the channel, or an admin.

* [allyourbase](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/allyourbase) - (admin only) Assume ownership of the channel you're in.
* [bitrate](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/bitrate)💳 - Set a server-wide custom bitrate for yourself.
* [channelinfo](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/channelinfo) - A debugging command to show game/bitrate info about users in your channel.
* [help](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/help) - Show info on how to use the bot.
* [invite](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/invite) - Gives you a link to invite the bot to a new server.
* [kick](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/kick) - Initiate a votekick to remove someone from your channel.
* [limit](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/limit)/[lock](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/limit) - Set the user limit of your channel.
* [name](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/name)💳 - Rename your voice channel (supports all template options).
* [nick](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/nick)💳 - Change how your name is shown in the channel name.
* [patreon](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/patreon) - Gives you a link to the support the bot developers.
* [ping](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/ping) - Test the response time of the bot.
* [private](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/private) - Prevent users from being able to join you directly.
* [public](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/public) - Make your channel public again after being private.
* [rename](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/rename)💳 - (admin only) Like [vc/name](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/name), but you can rename someone else's channel.
* [source](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/source) - Get a link to the source code of the bot.
* [transfer](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/transfer) - Give ownership of your channel to someone else.
* [unlimit](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/unlimit)/[unlock](https://github.com/gregzaal/Auto-Voice-Channels/wiki/command/unlimit) - Remove the user limit of your channel.
