# Service functions
* [User Management](#user-management)
## User Management

### `changePassword`

#### Parameters
- `currentPassword`: The user's existing password
- `newPassword`: The user's new password
#### Description
Changes the password of the currently signed in user. User has to be signed in to use this command.

### `createUserWithEmailAndPassword`

#### Parameters
 - `email`: The new user's email
 - `password`: The new user's password
#### Description
Creates a user with the given email and password. Email should not be already registered. 
Password requirements: 6 character long
#### Errors
 - `ERROR_EMAIL_ALREADY_USED`: Email is already in use.
 - `ERROR_EMAIL_NOT_VALID`: Email is not formatted properly.
 - `ERROR_WEAK_PASSWORD`: Password is too weak.
 - `ERROR_UNSUPPORTED_OPERATION`: The operation is not supported by backend.
 - `ERROR_UNKNOWN`: Unknown error. Most likely something not working properly. 
