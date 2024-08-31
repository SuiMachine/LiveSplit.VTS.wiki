Here are available function names and their descriptions that get called from Lua. Note that if the function is not defined, LiveSplit won't call it - you can use that to write more minimalistic code.

# OnStart
This is performed when you start a "run", ergo the timer starts.
```lua
function OnStart()
 -- Your code here
end
```

# OnPause
This is performed when the timer pauses. This is not performed on autosplitter pause, only a manual pause that would invalidate your run in any reasonable community.
```lua
function OnPause()
 -- Your code here
end
```

# OnReset
This is performed when you reset the timer. Probably a good place to cleanup some models you have spawned etc.
```lua
function OnReset()
 -- Your code here
end
```

# OnResume
This is performed when the timer resumes operations (starts after being paused). You should still reset a run instead, though.
```lua
function OnResume()
 -- Your code here
end
```

# OnUndoSplit
This is performed when you undo a split.
```lua
function OnUndoSplit()
 -- Your code here
end
```


# OnSkipSplit
This is performed when you skip a split.
```lua
function OnSkipSplit()
 -- Your code here
end
```

# OnSplit
This is performed when the timer splits. You can provide a custom logic here by accessing GetRunAsArray() or GetLiveSplitState(), but in most cases you probably want to rely on the functions OnSkipSplit() / OnRedSplit() / OnGreenSplit() / OnGoldSplit() - see below.
```lua
function OnSplit()
 -- Your code here
end
```

# OnRedSplit
This is performed when you split, but your run is behind the PB or when you have just lost PB (ergo you were in the "greens" and lost enough time that your current split already went into "reds")
```lua
function OnRedSplit()
 -- Your code here
end
```

# OnGreenSplit
This is performed when you split and your split ends up ahead of PB.
```lua
function OnGreenSplit()
 -- Your code here
end
```

# OnGoldSplit
This is performed when you split in the greens and get a new best segment (needs fixing as of now!).
```lua
function OnGoldSplit()
 -- Your code here
end
```