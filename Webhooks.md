# Webhooks
Webhooks is a mechanism which let you send server to serve notification upon events.
Webhook can be an action of a rule.<br>
See the rules section at the admin section.

To specify a webkooks endpoint, apply the path string in the setting page at the admin section.

### Receiving a Webhook Notification on your server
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