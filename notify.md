## Documentation
```
void notify(<string> title, <string> message)
```
**Note**: `void` means no values are returned

## Description
Creates an Infinite Yield message box appear with the title `title` and text `message`.

The message box looks like this:

![](https://files.catbox.moe/sdf4eg.png)

## Example
```lua
-- Note: This is just a snippet
["Function"] = function(args, speaker) 
     notify("Username", speaker.Name) 
end
```

## Additional Notes
This is a great alternative to using `game:GetService("StarterGui"):SetCore()` to make notifications.