## Conversations

In some cases, you may need to collect a lot of information from a user, which makes using commands less feasible. 
This is where the conversation DSL comes in. It can be used to collect information over many messages instead. 
Once you start a conversation, the bot will ask a series of questions to a target user and gather the responses.
Here is an example conversation: 

```kotlin
class DemoConversation : Conversation() {
    @Start
    fun conversation() = conversation {
        val name = blockingPrompt(WordArg) {
            "Please enter your name."
        }

        val age = blockingPromptUntil(
            argumentType = IntegerArg,
            initialPrompt = { "Please enter your age." },
            until = { it > 0 },
            errorMessage = { "Age must be positive!" }
        )

        respond("Nice to meet you $name! $age is a great age.")
    }
}
```

This DSL uses co-routines to prompt for values in "real time" as the conversation is executed. This means that you can process the input immediately after your prompt. The return type is based on the ArgumentType, meaning that the prompts will infer the proper type. The type of `age` is inferred to be `Int` due to the type declared by `IntegerArg`.

### Creating a conversation

To declare a conversation, first start with extending your class from `Conversation`.
This is what DiscordKt is looking for when deciding what is and isn't a conversation.

Next, create your conversation function and annotate it with `@Start` and use the `conversation` block to build your steps.
This is how DiscordKt knows which function to call when you want to start your conversation.

### Getting your input

To get input from a user, you can either use `blockingPrompt` or `blockingPromptUntil`.

The `prompt` is the question asked to the user via DM. You can either provide a simple `String` or use the [EmbedDSL](dsl/Embed) to produce a `MessageEmbed`.

These blocks accept an `ArgumentType`, just like a command. This is the type of data you're trying to produce. If the user's answer is not parsed successfully by the ArgumentType, the question will be asked again until it is passed.

### Starting a conversation

To start conversations, we make use of the `ConversationService`. 
This [service](annotations/Services) is injected into DiscordKt on startup, so you just need to request it. 
Once you have the service, you call `ConversationService#startConversation<T>(user: User, vararg arguments: Any)` where `T` is your conversation type. 

You can see an example of that here:

```kotlin
@CommandSet("Conversation Demo")
fun conversationCommands(conversationService: ConversationService) = commands {
    command("Conversation") {
        description = "Start an example conversation."
        execute {
            conversationService.startConversation<DemoConversation>(it.author)
        }
    }
}
```

That's it! Now the target user will receive the first prompt.