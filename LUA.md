
# Documentation for New Lua Functions in FlatEngine

## Overview
This documentation describes the new functions and features introduced in the FlatEngine application, which utilizes the NLua library to enable scripting with Lua. This integration allows for dynamic behavior and interactions in the FlatEngine environment.

## New Lua Functions

### 1. `system.sendMessage(message)`
- **Description**: This function allows Lua scripts to send messages to the C# application, utilizing the `SendMessage` method defined in the `Form1` class.
- **Usage**: 
```lua
system.sendMessage("Hello from Lua!")
```

### 2. `WhenStarted()` 
- **Description**: A function that can be defined in the Lua script and will be called when the C# application runs the Lua code. It allows the user to execute custom initialization code upon starting.
- **Usage**: 
```lua
function WhenStarted()
    system.sendMessage("The game has started!")
end
```

### 3. `WhenUpdated()`
- **Description**: A Lua function that is called at regular intervals defined by the `updateTimer`. This can be used for updating game state or performing actions at a consistent rate.
- **Usage**: 
```lua
function WhenUpdated()
    -- Update game logic here
end
```

### 4. `WhenLUUpdated()`
- **Description**: Similar to `WhenUpdated`, but this function is invoked at a different interval defined by the `lateUpdateTimer`. This is useful for operations that need to occur after the main update cycle.
- **Usage**: 
```lua
function WhenLUUpdated()
    -- Perform late updates here
end
```

## Error Handling
The application includes error handling for Lua execution. If any errors occur during the execution of Lua code, they are caught and displayed in a message box. This allows for easier debugging of Lua scripts.

### Example of Error Handling
```lua
-- This will trigger an error if not defined
startFunction = lua["WhenStarted"] as LuaFunction
if startFunction != nil then
    startFunction.Call()
else
    system.sendMessage("Function 'WhenStarted()' not found.")
end
```

## Timer Intervals
The application sets two different timer intervals for Lua script execution:
- **Update Timer**: Invokes the `WhenUpdated()` function every 10 ms.
- **Late Update Timer**: Invokes the `WhenLUUpdated()` function every 100 ms.

These timers can be adjusted based on the needs of the application to optimize performance.

## Integration with the FlatEngine
The Lua scripting capabilities provide a powerful way to extend the functionality of the FlatEngine application. Developers can write custom scripts to control shapes, respond to user inputs, and manipulate the game state without needing to recompile the application.

## Conclusion
The integration of Lua scripting into FlatEngine enhances its extensibility and usability. This documentation provides an overview of the new functions available to Lua scripts and how they can be utilized to interact with the FlatEngine environment. Developers are encouraged to explore the scripting capabilities to fully leverage the potential of their applications.

