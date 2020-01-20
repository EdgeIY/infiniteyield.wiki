## Documentation
```
void execCmd(<string> cmdStr, <Player> speaker)
```

## Description
Executes the command `cmdstr` from `speaker`'s perspective.

## Example
```lua
--Note: This is just a snippet
["Function"] = function(args,speaker)
  execCmd("rj",speaker)  
end
```