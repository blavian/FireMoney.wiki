## POST /api/auth/login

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

## POST /api/auth/sign-up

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

## POST /api/months

Creates a new budget month. Budget months can only be created if the adjacent month already exists for copying. For example: if April exists then March can be created, but a user cannot create a budget month for May without first creating a budget month for March. This continuity, or chaining of budget months, allows for copying of previous months' data.

### Body Parameters
| Name | Type | |
|------|------|-|
| `month_int` | integer | Number of month in the year, e.g. 11 = November |
| `copy_previous` | boolean | If `true` the app will copy last month's budget groups and items, and all copied items' `paid` values will be set to 0. Additionally, `amount` field values from month, group and items are copied over. If `false` then the new budget month will be empty, i.e. with no groups or items. |

### Responses
| Message | Code | |
|-|-|-|
| `success` | 201 | Budget month created; month details sent in JSON response |
| `continuity_failure` | 400 | Month could not be created because the previous month does not yet exist |

## GET /api/months

Retrieves the collection of a user's active budget months.

### Responses
| Message | Code | |
|-|-|-|
| `success` | 200 | There is literally no way you can get an error response from the api with this route; returns budget id, month_int, year_int for each budget month |

## GET /api/months/<int: id>

Retrieves a single budget month by id.

### Responses
| Message | Code | |
|-|-|-|
| `success` | 200 | Budget found by Postgres lookup; returns full scope budget details |
| `month_not_found` | 404 | Budget not found by Postgres lookup |
