## Documentation
```
void refresh(<Player> p)
```
**Note**: `void` means no return values

## Description
Refreshes player `p`.

## Example
```lua
--Note: This is just a snippet
["Function"] = function(args,speaker) 
  for k,v in pairs(getPlayer(arg[1]),speaker) do
    refresh(Players[v])
  end
end
```