## Documentation
```
boolean tools(<Player> p)
```

## Description
Returns `true` if player `p` has tools; otherwise, `false` is returned.

## Example
```lua
--Note: This is just a snippet
["Function"] = function(args,speaker) 
  if tools(args[1]) then
    notify("Info",args[1].." has tools!")
  end
end
```