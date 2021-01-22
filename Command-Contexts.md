ACF Javacord comes with some pre-defined command context handlers for generic Javacord. These include:
- `TextChannel` / `ServerTextChannel`,
- `User`,
- `Role`.

Additionally, ACF Javacord comes with a `Member` object, which represents a `User` within a server's context. It contains all server-specific information and methods of a `User`, and can be used as a command parameter:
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