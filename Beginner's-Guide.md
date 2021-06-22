# Installation
Add the .jar file to a new `/libs` folder (or a different one) within the project.
### Maven
```xml
<repositories>
    <repository>
        <id>aikar</id>
        <url>https://repo.aikar.co/content/groups/aikar/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>co.aikar</groupId>
        <artifactId>acf-core</artifactId>
        <version>0.5.0</version>
    </dependency>
    <dependency>
        <groupId>nl.greenadine</groupId>
        <artifactId>acf-javacord</artifactId>
        <version>0.2</version>
        <scope>system</scope>
        <systemPath>${project.basedir}/libs/javacord-0.1.1.jar</systemPath>
    </dependency>
</dependencies>
````
### Gradle
````gradle
repositories {
    flatDir {
        dirs 'libs'
    }
    
    maven { url = "https://repo.aikar.co/content/groups/aikar/" }
}

dependencies {
    implementation 'co.aikar:acf-core:0.5.0-SNAPSHOT'
    implementation files('libs/acf-javacord-0.2.jar')
}
````

# Creating a command manager

To create a new command manager, you first want to create a command config provider class to manage the bot's prefix(es). To do that, create the following class:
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