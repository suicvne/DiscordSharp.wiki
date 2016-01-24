This section will hopefully contain the most recent *DiscordSharp* changes that may or may not (but probably will) break your bot's code.

## `SendMessageToChannel`, `Channel.SendMessage`, `EditMessage`

All 3 of these methods now return a `DiscordMessage` object.

## `DiscordServer.owner_id`

`owner_id` has been removed. Instead, please use `DiscordServer.owner` which will return a `DiscordMember` object of the owner of the server.

## `ChangeBotUsername`

`ChangeBotUsername` has been renamed to `ChangeClientUsername`. Functionality is still the same.

## `ChangeBotInformation`

`ChangeBotInformation` has been renamed to `ChangeClientInformation`. Functionality is still the same.

## `ChangeBotPicture`

`ChangeBotPicture` has been renamed to `ChangeClientAvatar`. Functionality is still the same.

## `OnDebugMessageReceived`

This event has been changed to `TextClientDebugMessageReceived`. Internally, DiscordSharp has two separate loggers for the main text client and the new(ish) voice client. `LoggerMessageReceivedArgs.message` should be replaced with `LoggerMessageReceivedArgs.message.Message` to get the raw text. Alternatively, you can also get the level and timestamp associated with the debug message.