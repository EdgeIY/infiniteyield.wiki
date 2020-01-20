## Documentation
```
boolean isNumber(<any> value)
```

## Description
Returns a boolean depending on whether `value` is a number.

## Example
```lua
--Note: This is just a snippet
["Function"] = function(args,speaker) 
  -- assume this was typed in: command 100
  print(isNumber(args[1])) --> true
end
```