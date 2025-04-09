# Command Design pattern

### Command Interface
Defines the structure of all commands. The interface aspect is implemented by enforcing all methods to throw an error if called directly.
```js

export class Command {
  constructor(description) {
    this.description = description;
  }
  
  execute() {
    throw new Error("Execute method must be implemented by concrete commands");
  }
  
  undo() {
    throw new Error("Optional: Implement undo functionality");
  }
  
  getDescription() {
    return this.description;
  }
}
```

## Command Invoker
This class takes care of executing commands in the list of commands. Each invoker stores the commands that were added to the command Queue. For instance, an `Organizer` can send modification requests for an Event. They are added to the commandInvoker's queue for that specific event to be executed when the `Designated Executive` approves them.

```
/**
 * CommandInvoker - Manages command execution flow
 */
export class CommandInvoker {
  constructor() {
    this.commandQueue = [];
    this.executedCommands = [];
  }
  
  addCommand(command) {
    this.commandQueue.push(command);
    return this;
  }
  
  async executeAll() {
    const results = [];
    for (const command of this.commandQueue) {
      try {
        const result = await command.execute();
        this.executedCommands.push(command);
        results.push({ command, success: true, result });
      } catch (error) {
        results.push({ command, success: false, error });
      }
    }
    this.commandQueue = [];
    return results;
  }
  
  async executeSingle(command) {
    try {
      const result = await command.execute();
      this.executedCommands.push(command);
      return { success: true, result };
    } catch (error) {
      return { success: false, error };
    }
  }
  
  async undoLast() {
    const command = this.executedCommands.pop();
    if (!command || typeof command.undo !== 'function') {
      return { success: false, error: 'Nothing to undo' };
    }
    
    try {
      const result = await command.undo();
      return { success: true, result };
    } catch (error) {
      // Put it back if undo fails
      this.executedCommands.push(command);
      return { success: false, error };
    }
  }
  
  clearQueue() {
    this.commandQueue = [];
  }
  
  getPendingCommands() {
    return this.commandQueue.map(cmd => cmd.getDescription());
  }
}
```