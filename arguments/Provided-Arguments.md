## Provided Arguments

Below is a list of arguments provided by DiscordKt out of the box. These are written to satisfy the most commonly needed arguments when creating a Discord bot. As such, this list is subject to change over time.

 - **BooleanArg** - Accepts a (case insensitive) boolean argument - `true` and `false` by default, but can be modified.
 - **CategoryArg** - Accepts a category by ID or by name.
 - **CharArg** - Accepts a single character.
 - **ChoiceArg** - Accepts a choice from a list of choices provided. 
e.g. `ChoiceArg("BestLetter", "A", "B", "C")` note: the first arg in every ArgumentType is always the `name`.
 - **CommandArg** - Accepts a DiscordKt command.
 - **DoubleArg** - Accepts a Double value.
 - **EitherArg** - Accepts either the left OR the right arg. e.g `expect(UserArg or TextChannelArg)` returns `Either<User, TextChannel>`
 - **FileArg**  - Accepts a file as an attachment.
 - **GuildArg** - Accepts a guild by ID.
 - **HexColorArg** - Accepts a color as a hexadecimal value.
 - **IntegerArg** - Accepts an Integer value.
 - **IntegerRangeArg** - Accepts an Integer value within a range.
 - **ManualArg** - Manual parsing - everything must be handled by you.
 - **MemberArg** - Accepts a member by ID or mention.
 - **MessageArg** - Accepts a message by ID.
 - **MultipleArg** - Accepts multiple arguments of the same ArgumentType.
 - **QuoteArg** - Accepts multiple arguments surrounded with quotation marks. 
 - **RoleArg** - Accepts a role by ID, name, or mention. 
 - **SentenceArg** - Accepts multiple words worth of strings, e.g `!something a b c`, `a b c` would be a valid sentence arg.
   So would just `a`, though.
 - **SplitterArg** - Takes all of the arguments and returns a list split by a delimiter, `|`. E.g. `first | second | ...`
 - **TextChannelArg** - Accepts a text channel by ID or mention.
 - **TimeStringArg**- Accepts timestrings, e.g:
    - 1d 10h 5m 
    - 1 day 10 hours 5 minutes
    - 12 hours 10minutes 3s
 - **UrlArg** - Accepts any URL matching a provided regex, you may want to craft your own UrlArg or use a SentenceArg if you
   use some non-standard URLs.
 - **UserArg** - Accepts a user as an ID or mention. 
 - **VoiceChannelArg** - Accepts a voice channel by ID.
 - **WordArg** - Accepts a single word.

### Custom Arguments
There are also plenty of times when you might want to create your own ArgumentType instead of using one from the list above. To find out more about this, see the [Custom Arguments](arguments/Custom-Arguments) page.