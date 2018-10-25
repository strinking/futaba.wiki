Assumes your prefix is `!`. This is configurable using the `prefix` command.

## Informational
`!uinfo [user]` - Gets information about a user. (Yourself if no argument is provided). User specifications are very flexible, allowing raw IDs, mentions, username#0000, nickname, etc.  
`!ufind [description]` - Performs a fuzzy search on all known users, listing them from closest to furthest match.  
(TODO)

## Moderation
(TODO)

## Configuration
`!prefix` - Gets the bot's current prefix. If the current guild does not have one, the default prefix is used.  
`!prefix <value>` - Sets the bot's prefix. (A trailing `_` is converted into a space). Requires moderator permissions.  
`!prefix _` - Clears the bot's prefix, setting it to whatever the default is.  
(TODO)

## Miscellaneous
`!ping` - Ensures the bot is running, and gives message latency.
`!randomemoji` - Sends a random emoji from all the guilds the bot is in.