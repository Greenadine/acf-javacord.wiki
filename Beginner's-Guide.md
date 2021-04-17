# Installation
For installing ACF-Javacord, see the project's [readme file](https://github.com/Greenadine/acf-javacord#readme).

# Creating a command manager

To create a new command manager, you first want to create a command config provider class to manage the bot's prefix(es`). To do that, create the following class:
```java
public class ExampleCommandConfig implements CommandConfig {

    @NotNull
    private final List<String> commandPrefixes = new CopyOnWriteArrayList<>(new String[] {"e!"});

    @NotNull
    @Override
    public List<String> getCommandPrefixes() {
        return commandPrefixes;
    }
}
```

After you've created your config provider, use it to create a `JavacordCommandManager`, like this:
```java
JavacordCommandManager commandManager = new JavacordOptions().configProvider(new ExampleCommandConfig()).create( [DiscordApi instance here] );
```

# Using the command manager
For registering commands, custom command contexts, conditions and replacements, please consult the [ACF wiki](https://github.com/aikar/commands/wiki).