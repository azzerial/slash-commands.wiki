Once you have [created a Slash Command](https://github.com/Azzerial/slash-commands/wiki/Create-a-Slash-Command), the next step is to add it to your bot (application). The process is fairly easy.

#### 1. Register your commands

When creating the `SlashClient`, you can register as many commands as you wish. In order do so, add the commands you want to register to the `SlashClientBuilder` using either:

* `SlashClientBuilder#addCommand(Object command)` - to register command one by one
* `SlashClientBuilder#addCommands(Object... commands)` - if you prefer registering commands in bulk

> **Tip:** You can use call the `#addCommands` multiple time to group the commands you are registrating. This helps in organising the code visually.  

Here is an example:

```java
final SlashClient slash = SlashClientBuilder
    .create(jda)
    .addCommands( // global commands
        new GlobalCommand(),
        ...
    )
    .addCommands( // bot support guild commands
        new PingCommand(),
        new RestartCommand(),
        ...
    )
    .addCommands( // other guild only commands
        new PremiumCommand(),
        ...
    )
    .build();
```

#### 2. Manage your commands

It is now time to bring the commands online. Get the command you want to manage by its tag:

```java
final SlashCommand command = slash.getCommand("tag");
```

You can now decide what to do with the command:

* upsert (update or insert) a command
  * `SlashCommand#upsertGlobal()` - add a command globally
  * `SlashCommand#upsertGuild(Guild guild)` - add a command to a guild
* delete a command
  * `SlashCommand#deleteGlobal()` - delete a command added globally
  * `SlashCommand#deleteGuild(Guild guild)` - delete a command added to a guild
* retrieve a [command privileges](https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/interactions/commands/privileges/CommandPrivilege.html)
  * `SlashCommand#retrieveGlobalPrivileges(Guild guild)` - retrieve the command privileges of a guild (for commands added globally)
  * `SlashCommand#retrieveGuildPrivileges(Guild guild)` - retrieve the command privileges of a guild (for commands added to guilds)
* update a [command privileges](https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/interactions/commands/privileges/CommandPrivilege.html)
  * `SlashCommand#updateGlobalPrivileges(Guild guild, CommandPrivilege... privileges)` - update the command privileges of a guild (for commands added globally)
  * `SlashCommand#updateGuildPrivileges(Guild guild, CommandPrivilege... privileges)` - update the command privileges of a guild (for commands added to guilds)

Taking the example from before, we would want to do something like:

```java
// global commands
slash.getCommand("global_command").upsertGlobal();

// bot support guild commands
final Guild supportGuild = ...;

slash.getCommand("ping_command").upsertGuild(supportGuild);
slash.getCommand("restart_command").upsertGuild(supportGuild);

// other guild only commands
final List<Guild> premiumGuilds = ...;

premiumGuilds.forEach(guild -> {
    slash.getCommand("premium_command").upsertGuild(guild)
});
```