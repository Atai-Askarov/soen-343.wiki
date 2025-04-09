# Command Design pattern

### Command Interface
Defines the structure of all commands. The interface aspect is implemented by enforcing all methods to throw an error if called directly.
```js
export class Command {
  constructor(type, description) {
    this.type = type;
    this.description = description;
    this.timestamp = new Date();
    this.status = 'pending'; // pending, approved, rejected
    this.id = Date.now().toString() + Math.random().toString(36).substr(2, 5);
  }
  
  execute() {
    throw new Error("Execute method must be implemented by concrete commands");
  }
  
  getDetails() {
    return {
      id: this.id,
      type: this.type,
      description: this.description,
      timestamp: this.timestamp,
      status: this.status
    };
  }
}
```

## Command Invoker
This class takes care of executing commands in the list of commands. Each invoker stores the commands that were added to the command Queue. For instance, an `Organizer` can send modification requests for an Event. They are added to the commandInvoker's queue for that specific event to be executed when the `Designated Executive` approves them.

```js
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

## Concrete Command
Here is an example of a concrete command that implements the Command interface. This command is for creating an Event. Since this request needs to be approved by a `Designated Executive` it is sent first to the command queue.

```js
export class CreateEventCommand extends Command {
  constructor(eventData) {
    super(
      'CreateEvent', 
      `Create event "${eventData.eventname}" on ${new Date(eventData.eventdate).toLocaleDateString()}`
    );
    this.eventData = eventData;
  }
  
  async execute() {
    try {
      const response = await fetch('http://localhost:5000/create_event', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(this.eventData),
      });
      
      if (!response.ok) {
        const errorData = await response.json();
        throw new Error(errorData.message || 'Event creation failed');
      }
      
      return await response.json();
    } catch (error) {
      console.error('Event creation error:', error);
      throw error;
    }
  }
  
  getDetails() {
    return {
      ...super.getDetails(),
      eventName: this.eventData.eventname,
      eventDate: this.eventData.eventdate,
      eventLocation: this.eventData.eventlocation,
      eventType: this.eventData.event_type,
      speakerId: this.eventData.speakerid,
      organizerId: this.eventData.organizerid,
      venueId: this.eventData.venue_id
    };
  }
}
```