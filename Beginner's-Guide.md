# Installation
ACF Javacord is available on my public repository, and can be included into your project with either Maven, Gradle or SBT.

## Maven
```xml
<repositories>
    <repository>
        <id>aikar</id>
        <url>https://repo.aikar.co/content/groups/aikar/</url>
    </repository>
    <repository>
        <id>greenadine-dev-releases</id>
        <url>https://repo.greenadine.dev/releases/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>co.aikar</groupId>
        <artifactId>acf-core</artifactId>
        <version>0.5.1-SNAPSHOT</version>
    </dependency>
    <dependency>
        <groupId>dev.greenadine</groupId>
        <artifactId>acf-javacord</artifactId>
        <version>0.4.0</version>
    </dependency>
</dependencies>
```

## Gradle
```gradle
repositories {
    maven { url = 'https://repo.aikar.co/content/groups/aikar/' }
    maven { url = "https://repo.greenadine.dev/releases" }
}

dependencies {
    implementation 'co.aikar:acf-core:0.5.1-SNAPSHOT'
    implementation 'dev.greenadine:acf-javacord:0.4.0'
}
```

## SBT
```sbt
resolvers +=
    "greenadine-dev-releases" at "https://repo.greenadine.dev/releases/"

libraryDependencies ++= Seq(
    "dev.greenadine" %% "acf-javacord" %% "0.4.0"
)
```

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