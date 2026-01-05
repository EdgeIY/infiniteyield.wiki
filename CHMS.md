## Documentation
```
void CHMS(<Player> p)
```
**Note**: `void` means no return values

## Description
Adds Chams to player `p`.

## Example
```lua
-- Note: This is just a snippet
["Function"] = function(args, speaker)
    for i, v in pairs(getPlayer(args[1], speaker)) do
        CHMS(Players[v])
    end
end
```