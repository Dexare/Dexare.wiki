<div align="center">
<h1><code>🤖➕</code><br><br>Creating a Bot</h1>
</div>

This page will explain the basics of building a bot with Dexare.

### `🤖📄` Defining a Config
To start, you will need a configuration object. Dexare clients use a constructing object argument as it's config.  
You can use modules like [`dotenv`](https://npm.im/dotenv) or [`config`](https://npm.im/config) for this, but in this example, a JSON file will be used.

<details>
  <summary><img src="https://api.iconify.design/logos:javascript.svg" height="13"> JavaScript</summary>

```js
const { DexareClient } = require('dexare');
const config = require('./config.json');

const client = new DexareClient(config);
```
</details>
<details>
  <summary><img src="https://api.iconify.design/logos:typescript-icon.svg" height="13"> TypeScript</summary><br>

> This requires having `resolveJsonModule` enabled in the `tsconfig.json` compiler options.
```ts
import { DexareClient } from 'dexare';
import config from './config.json';

export const client = new DexareClient(config);
```
</details>

### `🤖⚙️` Managing the bot
If you want the [Eris Client](https://abal.moe/Eris/docs/Client), you can get that from `client.bot`.

To connect the bot to Discord, use `client.connect`.
```js
// Connects the bot to Discord. Use this instead of `client.bot.connect` so that modules can recognize the event.
await client.connect();

// Disconnects the bot to Discord. Use this instead of `client.bot.connect` so that modules can recognize the event.
await client.disconnect();
```

You can log events to console with `client.logToConsole`. Use this with `client.logErisEvents` to log Eris events to console.
```js
/**
 * Log events to console.
 * @param logLevel The level to log at.
 * @param excludeModules The modules to exclude
 */
client.logToConsole(logLevel: 'debug' | 'info' | 'warn' | 'error' = 'info', excludeModules: string[] = [])

/** Examples */
client.logToConsole('debug')                     // For development
client.logToConsole('info', ['some_dev_module']) // For production
```