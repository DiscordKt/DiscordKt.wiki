## Services

Services in DiscordKt are what contain your business logic. These are what should be doing the work behind the scenes. 

For this example, imagine a `DatabaseService`. This would be some object which connects to your database and performs operations. You wouldn't want to define this in each command, as it would be both redundant, and clutter. And with a service, you don't have to worry about the logistics of passing around instances where they're needed.

```kotlin
@Service
class DatabaseService {
    //...
}

@CommandSet("Moderation")
fun moderationCommands(databaseService: DatabaseService) = commands {
    command("Warn") {
        //DatabaseService is fully accessible here or in any other command in this function
    }
}
```

As you can see, to create a service, simply annotate something with `@Service`.
To get access to it, just accept it as a parameter. DiscordKt will figure it out and automatically pass everything into the right place. This includes CommandSets, Preconditions, Conversations, and even other Services.

Below is an example of such a case.

```kotlin
@Service
class A

@Service
class B(val a: A)

@Service
class C(val a: A, val b: B)
```

In this case it will figure out that A must be invoked first, then B, then C, and so on. Just ask for what you need and DiscordKt will figure it out.