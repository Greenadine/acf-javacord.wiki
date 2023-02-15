## Installation
### Installing to local repository (Recommended)
The first, and also recommended option is [installing it to your local repository](https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html). After doing this, add the following depending on which build tool you use:

#### Maven (pom.xml)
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
        <version>0.5.1-SNAPSHOT</version>
    </dependency>
    <dependency>
        <groupId>nl.greenadine</groupId>
        <artifactId>acf-javacord</artifactId>
        <version>[VERSION]</version> <!-- Replace '[VERSION]' with the version you want to use -->
    </dependency>
</dependencies>
```

#### Gradle (build.gradle)
```gradle
repositories {
    mavenLocal()
    maven { url = 'https://repo.aikar.co/content/groups/aikar/' }
}

dependencies {
    implementation 'co.aikar:acf-core:0.5.1-SNAPSHOT'
    implementation 'nl.greenadine:acf-javacord:[VERSION]' // Replace '[VERSION]' with version you want to use
}
```

### Add local .jar file
The second option is more of a "quick and dirty" solution, but it gets the job done. Follow the instructions listed below based on which build tool you use:

#### Maven (pom.xml)
_NOTE: Adding local files to your pom.xml is currently deprecated but still functional within Maven, therefore it is recommended you instead opt for option 1._

Add the following to your `pom.xml`:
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
        <version>0.5.1-SNAPSHOT</version>
    </dependency>
    <dependency>
        <groupId>nl.greenadine</groupId>
        <artifactId>acf-javacord</artifactId>
        <version>[VERSION]</version> <!-- Replace '[VERSION]' with the version you added to the local folder -->
        <scope>system</scope>
        <systemPath>file://[PATH]y</systemPath> <!-- Replace '[PATH]' with the path to the  -->
    </dependency>
</dependencies>
```

#### Gradle (build.gradle)
Add the .jar to a local folder on your computer wherever you prefer, and designate said folder as a local repository. Then, add the following to your `build.gradle`:
```gradle
repositories {
    flatDir {
        dirs 'libs'
    }
    
    maven { url = "https://repo.aikar.co/content/groups/aikar/" }
}

dependencies {
    implementation 'co.aikar:acf-core:0.5.1-SNAPSHOT'
    implementation files('libs/acf-javacord-[VERSION].jar') // Replace '[VERSION]' with the version you want to use
}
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