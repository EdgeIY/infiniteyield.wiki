## Documentation

```
boolean FindInTable(<table> t, <any> value)
```

## Description
Checks if a value exists in a table. Returns `true` if the value is found and `false` if the value is not found.

## Example
```lua
-- Note: This is just a snippet
-- Assume args[1] = "M4A1"
["Function"] = function(args, speaker)
    local weapons = {"AK-47", "M9", "Remington 870"}
    print(FindInTable(weapons, args[1])) --> false
end
```