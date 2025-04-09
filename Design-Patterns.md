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
**Example Usage**
```js
const invoker = new CommandInvoker();
invoker.addCommand(command);
invoker.executeAll();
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

## Command Service
Persistence Layer to store commands and maintain their status. Recreates commands from stored data and survives page/refresh or browser restarts.

```js
class CommandService {
    constructor() {
      this.loadCommands();
    }
    
    loadCommands() {
      try {
        const savedCommands = localStorage.getItem('pendingCommands');
        this.commands = savedCommands ? JSON.parse(savedCommands) : [];
      } catch (error) {
        console.error('Error loading commands:', error);
        this.commands = [];
      }
    }
    
    saveCommands() {
      try {
        localStorage.setItem('pendingCommands', JSON.stringify(this.commands));
      } catch (error) {
        console.error('Error saving commands:', error);
      }
    }
    
    addCommand(command) {
      this.commands.push(command);
      this.saveCommands();
      return command.id;
    }
    
    getCommands(status = null) {
      if (status) {
        return this.commands.filter(cmd => cmd.status === status);
      }
      return [...this.commands];
    }
    
    getCommandById(id) {
      return this.commands.find(cmd => cmd.id === id);
    }
    
    async approveCommand(id) {
      const commandIndex = this.commands.findIndex(cmd => cmd.id === id);
      if (commandIndex === -1) {
        throw new Error(`Command with ID ${id} not found`);
      }
      
      const command = this.commands[commandIndex];
      
      try {
        // Recreate the proper command object based on the stored data
        let executableCommand;
        switch (command.type) {
          case 'CreateEvent':
            const { CreateEventCommand } = await import('../patterns/commands/CreateEventCommand');
            executableCommand = new CreateEventCommand(command.eventData);
            break;
          // Add cases for other command types as needed
          default:
            throw new Error(`Unknown command type: ${command.type}`);
        }
        
        // Execute the command
        const result = await executableCommand.execute();
        
        // Update command status
        command.status = 'approved';
        command.executedAt = new Date();
        command.result = result;
        this.saveCommands();
        
        return { success: true, result };
      } catch (error) {
        command.status = 'failed';
        command.error = error.message;
        this.saveCommands();
        return { success: false, error: error.message };
      }
    }
    
    rejectCommand(id, reason) {
      const command = this.commands.find(cmd => cmd.id === id);
      if (!command) {
        throw new Error(`Command with ID ${id} not found`);
      }
      
      command.status = 'rejected';
      command.rejectedAt = new Date();
      command.rejectionReason = reason;
      this.saveCommands();
      
      return { success: true };
    }
    
    deleteCommand(id) {
      const initialLength = this.commands.length;
      this.commands = this.commands.filter(cmd => cmd.id !== id);
      
      if (this.commands.length === initialLength) {
        throw new Error(`Command with ID ${id} not found`);
      }
      
      this.saveCommands();
      return { success: true };
    }
  }
  
  const commandService = new CommandService();
  export default commandService;
```
**Example Usage: **
```js
commandService.addCommand(command); // Persists to localStorage
commandService.approveCommand(id);  // Admin operation
```

# Creating more Commands

##STEP 1: CREATE COMMAND

When creating more commands the first thing to do is to create a new file at `src/components/Command/DeleteEventCommand.js`

The command should look like this: 
```js
import { Command } from './Command';

export class CustomCommand extends Command {
  constructor(param1, param2) {
    super(
      'CustomCommand', // Command type identifier - MUST BE UNIQUE
      `This describes this custom command using "${param1}" and ${param2}` // Human-readable description
    );
    // Store all parameters needed for execution
    this.param1 = param1;
    this.param2 = param2;
  }
  
  // This method will be called when the command is executed
  async execute() {
    try {
      // Implement the actual operation here
      // For example, making an API call:
      const response = await fetch('http://localhost:5000/api/endpoint', {
        method: 'POST', // or GET, PUT, DELETE as appropriate
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          param1: this.param1,
          param2: this.param2
        })
      });
      
      if (!response.ok) {
        const errorData = await response.json();
        throw new Error(errorData.message || 'Operation failed');
      }
      
      // Return result data if needed
      return await response.json();
    } catch (error) {
      console.error('Command execution error:', error);
      throw error; // Re-throw to be handled by the command service
    }
  }
  
  // Add any additional methods needed for your command
  getDetails() {
    return {
      ...super.getDetails(),
      param1: this.param1,
      param2: this.param2
      // Add any other properties you want to expose
    };
  }
}

```
## STEP 2: UPDATE COMMANDSERVICE
You need to add your command to CommandService so other components can use it
```js
async approveCommand(id) {
   // ....
  }
  // ....
  try {
    // Recreate the proper command object based on the stored data
    let executableCommand;
    switch (command.type) {
      case 'CreateEvent':
        const { CreateEventCommand } = await import('../components/Command/CreateEventCommand');
        executableCommand = new CreateEventCommand(command.eventData);
        break;
      
      case 'CustomCommand': // 👈 ADD YOUR NEW COMMAND CASE HERE
        const { CustomCommand } = await import('../components/Command/CustomCommand');
        executableCommand = new CustomCommand(command.param1, command.param2);
        break;
        
      // Add other command types here...
      
      default:
        throw new Error(`Unknown command type: ${command.type}`);
    }
    
    // Rest of the method remains the same...
  } catch (error) {
    // Error handling...
  }
}
```
## STEP 3: CREATE COMPONENT THAT TRIGGERS THE COMMAND
This is where your component would normally perform the command; however, since we want only admins to approve it, we need to use the command pattern

```js
const CustomButton = ( {param1, param2}) =>{
  
   handleSubmit = async() =>{
       try{
       //...
      const command = new CustomCommand(param1, param2); //Create it
      commandService.addCommand(command); //Add it to the service
      // Show success message
      setMessage({
        type: 'success',
        text: 'Your request has been submitted for approval.'
      });
      } catch(error) { 
       //.. Error handling
    }
  }
```



