Welcome to the JJDebug wiki!

This is meant for use with Love2d.  Designed in version 11.3
This helps you keep track of variables without spamming the console and makes it available in game.

This should be pretty simple to use.

```lua
jjdebug = require("jjdebug") -- grab the library

function love.load()
  jjdeb = jjdebug:newDebug(50, 50) -- this creates a debug object at x = 50 y = 50.
  jjdeb:addTracker("Hello!", "world")
end

function love.update(dt)
  jjdeb:update(dt) -- updates it and removes any objects that have been there for long enough.
end

function love.draw()
  jjdeb:draw() -- draws it
end
```



### newDebug(x, y[, width, height])
this creates new box to house your trackers.

### setVisible(boolean)
determines if love2d should draw the debug box

### setTextColor(r,g,b[,a]) / setBackgroundColor(r,g,b[,a])
both are similar.  can be passed in two ways.  
1. passing everything with table through first parameter.  {1,0,0,1} for red
2. passing individually (1,0,0,1)

### setPosition(x,y)
### setDimensions(width, height)
both self explanatory, dimensions can be nil

### setAlignment(horizontal, vertical)
horizontal can be "left" or "right" or nil/false
vertical can be "top" or "bottom" or nil/false
this sets draw location to be left aligned or right aligned. 
if dimensions are not nil, right alignment will position based off of longest tracker

### addTracker(varname, value)
this is the tracker system.  varname is used to associate values to one variable to prevent spamming.
you can put this in a loop such as love.update, but you may want to consider setValue()

### setValue(varname, value)
only sets the value of varname tracker.  Less operations than addTracker

### setTrackerTimer(varname, value)
sets the timer to fade out until deleted.  

### setTrackerFadeTimer(varname, value)
sets how far in the timer before it fades out.  0 for no fade 
note: entering 0 does not disable it from being deleted.  see setTicker()

### setTicker(bool)
sets if it can be deleted with time

### displayVarName(varname, bool)
sets if you want to display only the value, or begin with it's varname.

### removeTracker(varname)
deletes a tracker

## Get functions
### trackerExists(varname)
returns if varname is an existing tracker.

