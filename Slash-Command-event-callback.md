Creating a Slash Command callback is simply done by adding a `@Slash.Handler` annotation to a method.

```java
@Slash.Tag("example")
@Slash.Command(
    name = "example",
    description = "For demonstration purposes only"
)
public final class ExampleCommand {

    /* Methods */

    @Slash.Handler()
    public void example(SlashCommandEvent event) {}
}
```

There are still a few things to be aware of:

* the method must only have one parameter, being of the `SlashCommandEvent` class type
* the method must be `public`
* there can only be one single callback per [command path](https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/interactions/commands/CommandInteraction.html#getCommandPath())

#### Subcommand groups and subcommands callbacks

The `@Slash.Handler` has a single non-required parameter `value` which corresponds to the [command path](https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/interactions/commands/CommandInteraction.html#getCommandPath()) of the callback.
<br>You need to define a callback per path (subcommand group or subcommand).

> **Note:** The path value of the `@Slash.Handler` does not contain the root command name.

For instance, the following command paths:

```
registry/admin/add
registry/admin/remove
registry/member/add
registry/member/remove
```

Are mapped to the following `@Slash.Handler` annotations:

```java
@Slash.Handler("admin/add")
@Slash.Handler("admin/remove")
@Slash.Handler("member/add")
@Slash.Handler("member/remove")
```