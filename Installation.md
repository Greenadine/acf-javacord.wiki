ACF Javacord is available on my public repository, and can be included into your project with either Maven or Gradle.

## Maven
```xml
<repositories>
    <repository>
        <id>aikar</id>
        <url>https://repo.aikar.co/content/groups/aikar/</url>
    </repository>
    <repository>
        <id>greenadine-dev-snapshots</id>
        <url>https://repo.greenadine.dev/snapshots/</url>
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
        <version>0.5.0-SNAPSHOT</version>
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
    implementation 'dev.greenadine:acf-javacord:0.5.0-SNAPSHOT'
}
```