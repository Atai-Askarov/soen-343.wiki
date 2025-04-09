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