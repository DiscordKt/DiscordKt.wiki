## Embeds

To create embeds using DiscordKt, you are provided with the `embed` builder. This provides a set of properties, as well as several type-safe builders.

Here is an example embed:

```koltin
embed {
    title = "This is the embed title."
    description = "This is the embed description."
    color = Color(0x00bfff)

    author {
        name = it.author.fullName()
        iconUrl = it.author.effectiveAvatarUrl
    }

    field {
        name = "This is the field title."
        value = "This is the field description."
    }

    footer {
        iconUrl = it.discord.jda.selfUser.effectiveAvatarUrl
        text = "This is some footer text."
    }
}
```

### Property syntax

There are several elements of an embed that you can assign directly with property access. These are simple properties which have a single focus. Here is a list of such properties:

```kotlin
var title: String? = null
var description: String? = null
var color: Color? = null
var thumbnail: String? = null
var image: String? = null
var timeStamp: TemporalAccessor? = null
```

### Builder syntax

Some elements of an embed are a little more complicated than a basic assignment can handle. This is where builders are provided for you to use. These builders wrap a group of properties together.

The most common builder you will use is the `field` which contains these properties: `name`, `value`, and `inline`.

```kotlin
field {
    name = "This is the field title."
    value = "This is the field description."
    inline = false
}
```

You can also build an `author` and a `footer` as needed.

### Limitations

It is important to note that embeds have a [limitations](https://discordapp.com/developers/docs/resources/channel#embed-limits-limits) set by Discord. You are bound to these rules as a developer. Embeds that breach these limits in any way will not be built.