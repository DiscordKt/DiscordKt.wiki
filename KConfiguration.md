## KConfiguration

The KConfiguration is the DiscordKt configuration object. It is initialized inside the `configure` block within `startBot`. Below is a list of its fields and their purpose:
```kotlin
data class KConfiguration(
    var prefix: String = "+",
    var allowMentionPrefix: Boolean = false,
    var commandReaction: String? = "\uD83D\uDC40",
    var deleteMode: PrefixDeleteMode = PrefixDeleteMode.None,
    var deleteErrors: Boolean = false,
    var allowPrivateMessages: Boolean = false,
) {
    fun mentionEmbed(construct: EmbedDSLHandle.(GuildMessageReceivedEvent) -> Unit)
    fun visibilityPredicate(predicate: (VisibilityContext) -> Boolean = { _ -> true })
    fun colors(construct: ColorConfiguration.() -> Unit)
}
```
# Fields

### prefix
This is the prefix that the bot will respond to when registering command invocations. (`+help`)

### allowMentionPrefix
This allows you to mention the bot on discord instead of using the prefix. (`@Bot help`)

### commandReaction
This is the emoji that the bot will react to command invocations. `null` will disable reactions to commands.

### deleteMode
This is how the bot will handle the deletion of different types of invocations. The following options are:
- **Single** - Deletes the command invocation messages for commands invoked with a single prefix (`+`)
- **Double** - Deletes the command invocation messages for commands invoked with a double prefix (`++`)
- **None** - Does not delete any command invocations automatically.

### deleteErrors
This is a flag dictating whether or not a command responding with an error should delete this response after a set amount of time.

### allowPrivateMessages
This is a flag dictating whether or not commands executed inside a private channel are valid. Set this to `false` to force all commands to be guild-only.

# Functions

### mentionEmbed
An embed to be produced whenever the bot is mentioned (pinged). This is built with a lambda that exposes the message event for the message that mentions the bot. This allows you to configure the embed by guild, by channel, by user, or any way you like.

### visibilityPredicate
This predicate is used internally to decide whether a command is visible to a certain user, in a certain channel, etc.

### colors
The `colors` block contains color constants for embeds. This will change the color of things like the `help` menu and can be used to add a theme to your bot.
Below are the available colors and their default values.
- **successColor** (Color.GREEN)
- **failureColor** (Color.RED)
- **infoColor** (Color.BLUE)