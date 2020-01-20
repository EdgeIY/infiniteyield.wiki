## Documentation
```
void CHMS(<Player> p)
```
**Note**: `void` means no return values

## Description
Chams player `p`.

## Example
```lua
--Note: This is just a snippet
["Function"] = function(args,speaker)
  for k,v in pairs(getPlayer(args[1],speaker)) do
    CHMS(Players[v])
  end
end
```