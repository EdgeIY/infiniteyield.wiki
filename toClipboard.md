## Documentation
```
void toClipboard(<string> txt)
```
**Note**: `void` means no values are returned

## Description

Copies `txt` to the player's clipboard if their executor has a clipboard function.

## Example
```lua
-- Note: This is just a snippet
["Function"] = function(args, speaker) 
    toClipboard("https://discord.com/invite/roblox")
end
```