# Bot

## Methods
### **Request**
Makes a request with given method and provided data
#### Arguments
1. `String method` Method to pass
1. `Table data` Data to pass
1. `(Optional) Function callback` Callback if request had success

### **Queue**
Adds a function in bot's processing queue
#### Arguments
1. `Function func` Function to queue
1. `Vararg` Arguments to pass to function
#### Example
```lua
bot:Queue(function(bot, text, parseMode)
    bot:Request("sendMessage", {
        text = text,
        parse_mode = parseMode
    })
end, "Hello", "HTML")
```

### **SyncCommands**
Syncs all commands with Telegram, so we can use autocompletion

### **CreateCommand**
Creates a command

*Note: Always finish creation by Validate method*
#### Return
1. `Command command`
#### Example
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

### **CreateMessage**
Creates a message with text
### Return
1. `Message message`
### Example
```lua
bot:CreateMessage()
    :SetText("Hey, it's my first *message*")
    :SetParseMode("MarkdownV2")
    :SetSilent(true)
    :Everyone()
:Send()
```

### **CreateDice**
Creates a message with dice
### Return
1. `Dice dice`
### Example
```lua=
bot:CreateDice()
    :ChangeEmoji("bowling")
    :Everyone()
:Send()
```

### **CreateVote**
Creates a vote (poll)
### Return
1. `Vote vote`
### Example
```lua=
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

## Hooks
### **OnRequest**
Hook is called when request started
#### Return
1. `String method`
1. `Table data`

### **OnMessage**
Hook is called when bot has received a message

*Example: Someone typed in chat*
#### **Return**
1. `String text` Text, which received bot

### **OnCallback**
Hook is called when bot has received a callback query from Telegram

*Example: Button is pressed*
#### **Return**
1. `Table callbackData`

### **OnUpdate**
Hook is called when an update received from Telegram
#### Return
1. `Table result`

### **OnChatAdded**
Hook is called when a new chat has been added
#### Return
1. `String chatId`

### **OnChatRemove**
Hook is called when a chat has been removed
#### Return
1. `String chatId`

### **OnSave**
Hook is called when bot's data has been saved
