# Command Conditions
ACF Javacord provides 4 command conditions.

## owneronly
Prevents the usage of a (sub)command by anyone except for the bot's owner.
### Example:
```java
@Default
@Conditions("owneronly")
public void onCommand(JavacordCommandEvent event, String message) {
    event.reply(message)
}
```

## serveronly
Prevents the usage of a (sub)command outside servers.
### Example:
```java
@Default
@Conditions("serveronly")
public void onCommand(JavacordCommandEvent event, User user) {
    event.reply(user.getName());
}
```
NOTE: Having `Member` as a parameter will automatically mark a (sub)command as server only.

## grouponly
Prevents the usage of a (sub)command outside group chats.
### Example:
```java
@Default
@Conditions("grouponly")
public void onCommand(JavacordCommandEvent event, User user) {
    event.reply(user.getDiscriminatedName());
}
```

## privateonly
Prevents the usage of a (sub)command outside private chats (DMs).
### Example:
```java
@Default
@Conditions("privateonly")
public void onCommand(JavacordCommandEvent event, User user) {
    event.reply(user.getDiscriminatedName());
}
```