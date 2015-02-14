# Users
**Users have 4 basic fields:**
* id: Auto assignment on user creation
* username: The name or alias of the user in the system
* email: The main email address of the user, for the system to contact
* is active: yes/no user is active.

Extra meta data fields can be added by mention them in the app config file.
```js
exports.fields = [
  {key: 'firstName', name: 'First Name'},
  {key: 'lastName', name: 'Last Name'}
];
```

You can assign roles to a user.<br />

# Roles
**Roles have 2 fields:**
* id: Auto assignment on role creation
* name: The role human name.

Each role can have permissions.<br />
Permissions are basically a text to describe the premission.<br />
**For example:**
* 'can edit posts'
* 'can view articles'
* 'can access to top secret area'

(It's sould say something for you).

You can check user access permit by role or by specific permission.<br />
You can apply the same premisson to multiple roles.<br />
You can also use roles to group or tag users.