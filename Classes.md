# Bot

## Request
Makes a request with given method and provided data

### Arguments
`String method` Method to pass

`Table data` Data to pass

`(Optional) Function callback` Callback if request had success

## Queue
Adds a function in bot's processing queue

### Arguments
`Function func` Function to queue

`Vararg` Arguments to pass to function

### Example
```lua
bot:Queue(function(bot, text, parseMode)
  bot:Request("sendMessage", {
    text = text,
    parse_mode = parseMode
  })
end, "Hello", "HTML")
```