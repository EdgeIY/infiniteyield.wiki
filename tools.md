## Documentation
```
boolean tools(<Player> p)
```

## Description
Returns `true` if player `p` has tools; otherwise, `false` is returned.

## Example
```lua
-- Note: This is just a snippet
["Function"] = function(args, speaker) 
    if tools(speaker) then
        notify("Info", speaker.Name .. " has tools!")
    end
end
```