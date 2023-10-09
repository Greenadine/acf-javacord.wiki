ACF Javacord comes with some pre-defined command context resolvers for generic Javacord. Which command contexts are pre-defined depends on whether you're working with message- or slash commands. The following objects are supported for both kinds of commands:

* `DiscordApi` (Issuer-only)
* `Message` (Issuer-only)
* `Server` (Issuer-only)
* Channels
  * `ChannelType`
  * `ServerChannel`
  * `ServerTextChannel`
  * `ServerVoiceChannel`
  * `ServerForumChannel`
  * `ServerThreadChannel`
  * `ChannelCategory`
* Emojis
  * `Emoji`
  * `UnicodeEmoji`
  * `CustomEmoji`
  * `KnownCustomEmoji`

For message command-specific resolvers, see [[Message Command Context Resolvers]].

For slash command-specific resolvers, see [[Slash Command Context Resolvers]].