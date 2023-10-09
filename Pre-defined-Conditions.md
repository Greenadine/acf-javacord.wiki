## Owner-only
Prevents the usage of a (sub)command by anyone except for the bot's owner.
```java
@Default
@Conditions("owneronly")
public void onCommand(JavacordCommandEvent event, String message) {
    event.reply(message)
}
```

## Server-only
Prevents the usage of a (sub)command outside servers.
```java
@Default
@Conditions("serveronly")
public void onCommand(JavacordCommandEvent event, User user) {
    event.reply(user.getName());
}
```
NOTE: Having Member as a parameter will automatically mark a (sub)command as server only.

## Private-only
Prevents the usage of a (sub)command outside private chats (direct messages).
```java
@Default
@Conditions("privateonly")
public void onCommand(JavacordCommandEvent event, User user) {
    event.reply(user.getDiscriminatedName());
}
```