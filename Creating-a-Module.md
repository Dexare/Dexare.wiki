<div align="center">
<h1><code>🧩➕</code><br><br>Creating a Module</h1>
</div>

Modules help extend your events and handle them. You can get and set event variables during the event emission.

### `🧩` Example Module

<details>
  <summary><img src="https://api.iconify.design/logos:javascript.svg" height="13"> JavaScript</summary>

```js
const { DexareModule } = require('dexare');

class ExampleModule extends DexareModule {
  constructor(client) {
    super(client, {
      name: 'example',                // The name of the module, required
      requires: ['commands']          // The modules that this module depends on, optional
      description: 'A neat module.'   // The description of the module, optional
    });

    this.filePath = __filename;
  }

  // Fired when this module is loaded.
  load() {
    // Register any events from here such as creating messages.
    this.registerEvent('messageCreate', this.onMessage.bind(this));
  }

  // Fired when this module is being unloaded.
  unload() {
    // Removes any previously registered events.
    this.unregisterAllEvents();
  }

  // Example of using an event.
  async onMessage(event, message) {
    // Do some stuff with the event here.
  }
}

module.exports = ExampleModule;
```
</details>
<details>
  <summary><img src="https://api.iconify.design/logos:typescript-icon.svg" height="13"> TypeScript</summary>

```ts
import { DexareModule, DexareClient, ClientEvent } from 'dexare';
import Eris from 'eris';

export default class ExampleModule<T extends DexareClient> extends DexareModule<T> {
  constructor(client: T) {
    super(client, {
      name: 'example',                // The name of the module, required
      requires: ['commands']          // The modules that this module depends on, optional
      description: 'A neat module.'   // The description of the module, optional
    });

    this.filePath = __filename;
  }

  // Fired when this module is loaded.
  load() {
    // Register any events from here such as creating messages.
    this.registerEvent('messageCreate', this.onMessage.bind(this));
  }

  // Fired when this module is being unloaded.
  unload() {
    // Removes any previously registered events.
    this.unregisterAllEvents();
  }

  // Example of using an event.
  async private onMessage(event: ClientEvent, message: Eris.Message) {
    // Do some stuff with the event here.
  }
}
```
</details>

## `🧩💉` (un)Registering a Module
```js
const ExampleModule = require('./module');

// ...

// Load the module in the client.
client.loadModules(ExampleModule);

// Unloads the module from the client.
client.unloadModule('moduleName');
```

## `🧩🖇️` Handling Events
All [Eris events](https://abal.moe/Eris/docs/Client#event-callCreate) and Dexare events are able to be handled within a module. Along with the given properties of an event, Dexare provides a `ClientEvent` object as the first parameter. From the object, you can get and set variables that are apart of that particular event. For example, if you wanted to set a prefix before "messageCreate" was ran for the command handler, you can do this:
```js
/**       inside the load() function...      */
this.registerEvent(
  'messageCreate',
   this.onMessage.bind(this),
   // The `after` key may be confusing in this use case.
   // Think of it as the "commands" handler should be ran AFTER this one.
   { after: ['commands'] }
);

/**    inside the onMessage() function...    */
event.set('prefix', 'd!')
```
This adds on to the defined prefix in the config (if any) and recognizes it as a prefix when parsing.

<div align="center">

![](https://get.snaz.in/5aXwREc.png)

</div>

> Learn more about the event system [[here|The-Event-System]].

## `🧩📃` Logging with Modules
All modules have their own logger handler that sends events to Dexare's `logger` event for custom loggers to pick up on it.
```js
// The logger handler
this.logger

// Log to `debug`
this.logger.debug('stuff')

// Log to `warn`
this.logger.warn('stuff')
```

You can also listen to the `logger` event to use for any other logging module, such as [`winston`](https://npm.im/winston).
```js
/**       inside the load() function...      */
this.registerEvent(
  'logger',
   this.onLog.bind(this)
);
```