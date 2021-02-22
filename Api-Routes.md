### /api/auth/login

Logs a user in with credentials. A successful login attempt yields a session token response from the server.

### Body Parameters
| Name | Type |
|-|-|
| `email` | `string` |
| `password` | `string` |

### Responses
| Message | Code | |
|-|-|-|
| `success` | 200 | Route validation passed; user account located; user details sent in JSON response |
| `validation_errors` | 400 | Route validation failed; field errors sent in JSON response |
| `user_not_found` | 404 | Route validation passed; User lookup by email yields no results |
| `password_is_incorrect` | 400 | Route validation passed; user account located; JSON password value hash does not match the user account password hash |

### /api/auth/sign-up

Registers a new user account. On successful registration a user is automatically logged in and redirected to the home (budget) view.

### Body Parameters
| Name | Type | |
|-|-|-|
| `username` | `string` | Must be unique; may only contain alphanumeric characters, dashes (-), underscores (_) and cannot contain whitespace.
| `email` | `string` | Must be unique |
| `password` | `string` | Must contain at least one number, one uppercase alpha character, one lowercase alpha character, and one special character, and may not contain any whitespace.

### Responses
| Message | Code | |
|-|-|-|
| `success` | 201 | Route validation passed; user account created; user details sent in JSON response |
| `validation_errors` | 400 | Route validation failed; field errors sent in JSON response |
| `username_not_unique` | 400 | Route validation passed; username determined not unique while committing to data store |
| `email_not_unique` | 400 | Route validation passed; email determined not unique while committing to data store |