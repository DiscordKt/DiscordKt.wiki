## Data

Another annotation utility provided by DiscordKt is the `@Data` annotation, which automatically loads JSON files. This is particularly useful for configuration files and persistent storage. These can also be injected.

The data annotation takes a String which represents the `path` to the file. If the file exists on startup, it will be deserialized into an instance of the object you've annotated. 

```kotlin
@Data(path = "config.json", killIfGenerated = true)
class BotConfiguration(val prefix: String = "!", 
                       val ownerID: String = "my-id-here")
```

If the target file does not exist, it will be generated with the default values provided. You may also notice the `killIfGenerated` field. This tells DiscordKt how to behave if the file is generated instead of loaded. The default value is `true`.