<div align="center">
<h1><code>🚩</code><br><br>The Permissions System</h1>
</div>

Permissions are what you expect, but with Dexare, you can have custom permissions defined within the client.  
All [Discord permissions (through Eris)](https://abal.moe/Eris/docs/reference) are converted into permissions usable by Dexare.

```
               Eris  -->  Dexare

createInstantInvite  -->  discord.createinstantinvite
        kickMembers  -->  discord.kickmembers
         banMembers  -->  discord.banmembers
                     ...
```

There is also permissions created within Dexare for certain purposes.
| Permission Key       | Description                                                                                                |
|----------------------|------------------------------------------------------------------------------------------------------------|
| `dexare.elevated`    | Whether the user is in the list of elevated users in the bot config.                                       |
| `dexare.inguild`     | Whether the message is in a guild channel, returns `false` for User objects and `true` for Member objects. |
| `dexare.nsfwchannel` | Whether the message is in an NSFW channel, returns `false` for other objects.                              |

## `🚩➕` Registering a permission
You can create a permission with `client.permissions.register`. Permissions can be checked with `Message`, `User` or `Member` objects.

<details>
  <summary><img src="https://api.iconify.design/logos:javascript.svg" height="13"> JavaScript</summary>

```js
const Eris = require('eris');

// ...

client.permissions.register('bot.hasavatar', (object, event) => {
  // Permission objects will always have a `user` prop and may sometimes have a `member` and/or a `message` prop.
  // You can use the ClientEvent from `event`, it will not always be provided.

  return !!object.user.avatar;
});
```
</details>
<details>
  <summary><img src="https://api.iconify.design/logos:typescript-icon.svg" height="13"> TypeScript</summary>

```ts
import Eris from 'eris';

// ...

client.permissions.register('bot.hasavatar', (object, event) => {
  // Permission objects will always have a `user` prop and may sometimes have a `member` and/or a `message` prop.
  // You can use the ClientEvent from `event`, it will not always be provided.

  return !!object.user.avatar;
});

```
</details>
