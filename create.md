# Description
Make a new primary voice channel. When users join this channel, I'll make a new one for them and move them into it. By default primary channels are named "+ New Session" and placed at the top of your server, but you can safely rename it, move it around and change its permissions.

You can create as many primary channels as you want and place them in different areas of your server. They (and the secondary channels I create for them) will inherit the permissions of the category they are in by default.

If you move a primary channel into a private/restricted category, **make sure I have permission to create and edit voice channels there.**

Secondary channels will copy the perimissions, bitrate and user limit of their primary channel.

By default secondary channels will be placed above their primary channel. Use `vc/toggleposition` to place them below instead.
# Usage
`vc/create`
# Examples
`vc/create`