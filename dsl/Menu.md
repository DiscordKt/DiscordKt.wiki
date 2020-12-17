## Menu

Menus expand on the [embed functionality](dsl/Embed) already in DiscordKt by adding pagination. This allows you to have one message represent multiple pages of content. Declaring a menu is easy - just add some embeds. You can add as many embeds as you want, and DiscordKt does the rest.

### Creating a menu

```kotlin
menu {
    embed {
        title = "Page 1"
    }

    embed {
        title = "Page 2"
    }
}
```

When the menu is sent as a message, two reactions are added by default in order to navigate left and right. These are standard emoji arrows, but can be changed for each menu. Along with the ability to customize the default reactions, you can also configure your own reactions. 

### Custom reactions

The reaction builder accepts a reaction and the action that should be performed when the reaction is clicked. It exposes the current embed (page) for modification.

```kotlin
menu {
    //Adding your pages

    reaction("\uD83C\uDF08") { currentEmbed: EmbedBuilder ->
        val randomColor = Color((0..255).random(), (0..255).random(), (0..255).random())
        currentEmbed.setColor(randomColor)
    }
}
```

In this example, the rainbow emoji is added to the menu, and changes the color of the current page when pressed. All listeners are configured automatically once the menu is sent.