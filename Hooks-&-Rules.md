# Hooks
Hooks are event in the system which you can register to.<br>
**Available hooks:**
* afterUserCreated
* afterUserLogin
```js
var hooks = req.hooks;
hooks.on('afterUserCreated', function(user) {
  // Do somwthing with user.
});
```

# Rules
Rules is an event - condition - action mechanism.<br>
Usally rules will be use a hook as a trigger.<br>
The system rules are in the `/rules.js` file, where you can expend it.

# Webhooks
Webhooks is a mechanism which let you send server to serve notification apon events.
Webhook can be an action of a rule.<br>
For example:
```js
var hooks = req.hooks;
hooks.on('afterUserCreated', function(user) {
  webhook(user);
});
```
This will send a post request to an endpoint you specify on each user creation, and deliver the new user object.<br>
Webhooks are available on the `/rules.js` file.<br>
To specify a webkooks endpoint, apply the path string to the `webhooksURL` parameter in the config file.