While creating slash commands is mostly similar to creating message commands, there are a few key differences.

For general information on how to structure commands, consult the [ACF core wiki](https://github.com/aikar/commands/wiki/Command-Organization).

## Key differences
* **Slash commands do not support the usage of the `@CatchUnknown` annotation.** Each root command class, as well as any inner classes should at least have a single method annotated with `@Default`, or one or more methods annotated with `@Subcommand`.
* While slash commands do support inner classes, **they do not support nested inner classes**. This is because Discord (currently) does not support nested subcommand groups.