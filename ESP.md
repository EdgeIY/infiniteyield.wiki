## Documentation
```
void ESP(<Player> p)
```

## Description
ESP's player `p`.

## Example
```lua
--Note: This is just a snippet
["Function"] = function(args,speaker)
  for k,v in pairs(getPlayer(args[1],speaker)) do
    ESP(Players[v])
  end
end
```