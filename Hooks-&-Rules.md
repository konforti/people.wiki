# Hooks
Hooks are event in the system which you can register to.<br>
**Available hooks:**
* `afterUserCreated`
* `afterUserLogin`
```js
var hooks = req.hooks;
hooks.on('afterUserCreated', function(user) {
  // Do somwthing with user.
});
```

# Rules
Rules is an **event - condition - action** mechanism.<br>
Usally a rule will be use a hook as a trigger.<br>
The system's rules are in the `/rules.js` file, where you can expend it.

# Webhooks
Webhooks is a mechanism which let you send server to serve notification apon events.
Webhook can be an action of a rule.<br>
For example:
```js
var hooks = req.hooks;
hooks.on('afterUserCreated', function(user) {
  hooks.webhook(user);
});
```
This will send a post request to an endpoint you specify on each user creation, and deliver the new user object.<br>
To specify a webkooks endpoint, apply the path string to the `webhooksURL` parameter in the config file.

### Receiving a Webhook Notification
**PHP**
```php
// Retrieve the request's body and parse it as JSON
$input = @file_get_contents("php://input");
$event_json = json_decode($input);

// Do something with $event_json

http_response_code(200); // PHP 5.4 or greater
```

**NODE**
```js
// Using Express
app.post("/my/webhook/url", function(request, response) {
  // Retrieve the request's body and parse it as JSON
  var event_json = JSON.parse(request.body);

  // Do something with event_json

  response.send(200);
});
```

**Receiving Webhooks With a CSRF-protected Server**<br>
Your server may automatically check that POST request bodies it receives contain a CSRF token. This is an important security feature, However, it may also prevent your server from receiving legitimate webhooks. You may need to exempt from CSRF protection you use to receive webhooks.

**Responding to a Webhook**<br>
To acknowledge you received the webhook without any problem, your server should return a 2xx HTTP status code. 