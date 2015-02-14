## App client side
**Before login**<br>
Before login there is only one request for getting some display data, like, which social vendors are set.

**After login**<br>
Successful login or register returns a sid (Session ID) and a shalow user data, like user name, email and avatar. The sid is store in the cookie and available for your server.

**Profile form**<br>
Unlike Other forms, the profile form is a post-sid operation and its data is loads from People server upon request. The profile form let the user view and update his own profile fields and password.

## App server side
Exept the user profile form, all other post-sid operations are from your app server (server to server).
Using People [API] (https://github.com/konforti/people/wiki/API) you can retrive, update and control the access for your users.
For current user API, use the `people.sid` cookie value.