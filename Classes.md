**Note:** Asterisk after a method's name means that this method has an opposite method "Get" to return value
SetText* means that this class has GetText method aswell

# Bot

## Methods
### Request
Makes a request with given method and provided data

**Arguments**

1. `String method` Method to pass
1. `Table data` Data to pass
1. `(Optional) Function callback` Callback if request had success

**Example**
```lua
bot:Request("sendMessage", {
    text = "Hello",
    chat_id = "443322208"
})
```

### Queue
Adds a function in bot's processing queue

**Arguments**

1. `Function func` Function to queue
1. `Vararg` Arguments to pass to function

**Example**

```lua
bot:Queue(function(bot, text, parseMode, chatId)
    bot:Request("sendMessage", {
        text = text,
        parse_mode = parseMode,
        chat_id = chatId
    })
end, "Hello", "HTML", "443322208")
```

### SyncCommands
Syncs all commands with Telegram, so we can use autocompletion

### CreateCommand
Creates a [command](https://github.com/tochnonement/gtelegram/wiki/Classes#command)

*Note: Always finish creation by Validate method*

**Return**

1. `Command command`

**Example**

```lua
bot:CreateCommand()
    :SetName("dice")
    :SetDescription("Throw a dice")
    :SetCallback(function(bot, from)
        bot:CreateDice()
            :AddChat(from.id)
        :Send()
    end)
:Validate()
```

### CreateMessage
Creates a [message with text](https://github.com/tochnonement/gtelegram/wiki/Classes#message)

**Return**

1. `Message message`

**Example**

```lua
bot:CreateMessage()
    :SetText("Hey, it's my first *message*")
    :SetParseMode("MarkdownV2")
    :SetSilent(true)
    :Everyone()
:Send()
```

![Result](https://i.imgur.com/ZLWQ6IF.png)

### CreateDice
Creates a [message with dice](https://github.com/tochnonement/gtelegram/wiki/Classes#dice)

**Return**

1. `Dice dice`

**Example**

```lua
bot:CreateDice()
    :ChangeEmoji("bowling")
    :Everyone()
:Send()
```

### CreateVote
Creates a [vote (poll)](https://github.com/tochnonement/gtelegram/wiki/Classes#vote-poll)

**Return**

1. `Vote vote`

**Example**

```lua
bot:CreateVote()
    :SetQuestion("How are you today?")
    :AddOption("Awesome")
    :AddOption("Good")
    :AddOption("Ok")
    :AddOption("Bad")
    :SetAnonymous(false)
    :Everyone()
:Send()
```

![Result](https://i.imgur.com/nyavYQT.png)
    
## Hooks
### OnRequest
Hook is called when request started

**Return**

1. `String method`
1. `Table data`

### OnMessage
Hook is called when bot has received a message

*Example: Someone typed in chat*

**Return**

1. `String text` Text, which received bot

### OnCallback
Hook is called when bot has received a callback query from Telegram

*Example: Button is pressed*

**Return**

1. `Table callbackData`

### OnUpdate
Hook is called when an update received from Telegram

**Return**

1. `Table result`

### OnChatAdded
Hook is called when a new chat has been added

**Return**

1. `String chatId`

### OnChatRemove
Hook is called when a chat has been removed

**Return**

1. `String chatId`

### OnSave
Hook is called when bot's data has been saved

# Content
Base class used for inheritance
## Methods
### Send
Sends a content to Telegram
### CreateInlineKeyboard
Creates an inline keyboard

**Example**

```lua
local keyword = "Cat"

local message = bot:CreateMessage()
    message:SetText("What search engine use?")
    message:Everyone()

    local keyboard = message:CreateInlineKeyboard()

    keyboard:CreateButton()
    :SetText("Google")
    :SetUrl("http://www.google.com/search?q=" .. keyword)

    keyboard:CreateButton()
    :SetText("DuckDuckGo")
    :SetUrl("https://duckduckgo.com/?q=" .. keyword)
message:Send()
```

![Result](https://i.imgur.com/KKt3oKK.png)

**Return**
1. `InlineKeyboard keyboard`


### CreateReplyKeyboard
Creates an reply keyboard

**Return**
1. `ReplyKeyboard keyboard`

### CloseReplyKeyboard
Closes a reply keyboard

### AddChat
Adds a chat in message receivers' list

**Arguments**
1. `String chatId`

### RemoveChat
Removes a chat from message receivers' list

**Arguments**
1. `String chatId`

### Everyone
Adds every chat in message receivers' list

# Message
Inherits methods from Content
## Methods
### SetText*
Sets a text for a message

**Arguments**

1. `String text`


### SetParseMode*
Sets a parse mode for a message

**Available**
- MarkdownV2
- HTML

**Arguments**
1. `String parseMode`

# Dice
Inherits methods from Content
## Methods
### ChangeEmoji
Sets an emoji for a dice by a name

**Available**
- basketball
- darts
- football
- bowling
- casino
- dice

**Arguments**
1. `String emojiName`

# Vote (poll)
Inherits methods from Content
## Methods
### SetQuestion*
Sets a question (title) for a vote

**Arguments**
1. `String question`

### SetOptions*
Sets an option list for a vote

**Arguments**
1. `Table options`

### SetMultipleAnswers*
Allows people choose multiple options

**Arguments**
1. `Bool allow`

### SetClosed*
Immediately after creation closes a vote, maybe used for a preview vote

**Arguments**
1. `Bool close`

### SetLifeTime*
Sets a lifetime for a vote (in seconds)

**Arguments**
1. `Number seconds`

### SetCloseDate*
Sets a close date for a vote (Unix time)

**Arguments**
1. `Number unix`

### AddOption
Adds a option in a list

**Arguments**
1. `String text`

# Command
## Methods
### SetName*
Sets a name for a command

**Arguments**
1. `String name`

### SetDescription*
Sets a description for a command

**Arguments**
1. `String description`

### SetCallback*
Sets a callback for a command

**Arguments**
1. `Function callback`

### SetAliases*
Sets aliases list

**Arguments**
1. `Table aliases`

### AddAlias
Adds an alias for a command

**Arguments**
1. `String  alias`

### Validate
A method to finish command creation