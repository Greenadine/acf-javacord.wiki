# Command contexts
ACF Javacord comes with some pre-defined command context resolvers for generic Javacord. These include:
- `DiscordApi` (Issuer-only)
- `Message` (Issuer-only)
- `Server` (Issuer-only)
- `ChannelType`
- `User`
- `Channel` (Issuer-aware)
  - `PrivateChannel` (Issuer-only)
  - `GroupChannel` (Issuer-only)
  - `TextChannel` / `ServerTextChannel` (Issuer-aware)
  - `VoiceChannel` / `ServerVoiceChannel` (Issuer-aware)
- `Role`
- `Emoji`
  - `CustomEmoji`
    - `KnownCustomEmoji`

# Additional context objects
## Member
ACF Javacord comes with a `Member` object, which represents a `User` within a server's context. It contains all server-specific information and methods of a `User`, and can be used as a command parameter:
```java
@Default
public void onCommand(JavacordCommandEvent event, Member member) {
    // This displays either the User's nickname within the server of the context, or the username.
    event.reply(member.getDisplayName());
}
```

The `@Author` annotation can be applied to a `Member` as well, allowing for quick and easy retrieval of a `User`'s information within the context's server:
```java
@Default
public void onCommand(JavacordCommandEvent event, @Author Member member) {
    // This displays the display name of the User that issued the command within the context's server.
    event.reply(member.getDisplayName());
}
```
NOTE: Using the `Member` object as a parameter limits the usage of a command to within servers, as its context resolver retrieves the server in which a command is being invoked.

## UnicodeEmoji _(beta)_
ACF Javacord also comes with a `UnicodeEmoji` object, which allows for creating `Emoji` objects out of Unicode emojis, and can also be used as a command parameter:
```java
@CommandAlias("unicodetest")
public class UnicodetestCommand extends BaseCommand {

    @Default
    public void onCommand(JavacordCommandEvent event, UnicodeEmoji emoji) {
        // This will reply with the emoji itself.
        // E.g. "e!unicodetest :smile:" or "e!unicodetest \uD83D\uDE04" or "e!unicodetest 😄" would all result in the same emoji being used in the reply.
        event.reply(emoji.getMentionTag());
    }
}
```