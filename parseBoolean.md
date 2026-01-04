## Documentation

```
boolean parseBoolean(<string> raw, <string> default)
```

**Note**: `default` is optional and not required

## Description

Returns `true` if `raw` matches one of these strings: `true`, `t`, `1`, `yes`, `y`, `on`, `enable`, `enabled`.

Returns `false` if `raw` matches one of these strings: `false`, `f`, `0`, `no`, `n`, `off`, `disable`, `disabled`.

Returns what you've used for `default` (or `false`) if none of the above strings were matched.

## Example
```lua
-- Note: This is just a snippet
-- Example of a possible command: shouldreset true
["Function"] = function(args, speaker) 
    if parseBoolean(args[1]) then
        print("Player should reset.")
    else
        print("Player should not reset.")
    end
end
```
