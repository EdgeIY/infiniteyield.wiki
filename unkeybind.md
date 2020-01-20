## Documentation
```
void unkeybind(<string> cmd, <string> key)
```
**Note**: `void` means no return values

## Description
Unbinds `key` from `cmd`. The value of `key` should be `tostring(Enum.KeyCode.KEY))`.

## Example
```lua
--Note: This is just a snippet
["Function"] = function(args,speaker)
  unkeybind('esp',tostring(Enum.KeyCode.W))
end
```