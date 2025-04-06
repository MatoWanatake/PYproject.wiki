# API Backend Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Users
```
GET /api/auth
GET /api/auth/logout
POST /api/auth/login
POST /api/auth/signup
```

# Expense
```
GET /api/expenses
POST /api/expenses
PUT /api/expenses/:id
DELETE /api/expenses/:id 
```

# Expense Debits
```
GET /api/expenses/:id/debits
POST /api/expenses/:id/debits
DELETE /api/expenses/:id/debits

PUT /api/expense-debits/:id
DELETE /api/expense-debits/:id
```

# Expense Credits
<details>
     <summary>
        <code>GET</code>
        <code><b>/api/expense-credits/user/:id</b></code>
        <code>(get all credits paid to a user)</code>
    </summary>

##### Parameters

> | name     |  type     | data type | description                               |
> |----------|-----------|-----------|-------------------------------------------|
> | id       |  required | string    | The id of the user the credit was paid to |

##### Responses

> | http code | content-type                      | response                             |
> |-----------|-----------------------------------|--------------------------------------|
> | `200`     | `application/json`                | `{...}`                              |
</details>

<details>
     <summary>
        <code>GET</code>
        <code><b>/api/expense-credits/group/:id</b></code>
        <code>(get all credits paid to a group)</code>
    </summary>

##### Parameters

> | name     |  type     | data type | description                                |
> |----------|-----------|-----------|--------------------------------------------|
> | id       |  required | string    | The id of the group the credit was paid to |

##### Responses

> | http code | content-type                      | response                             |
> |-----------|-----------------------------------|--------------------------------------|
> | `200`     | `application/json`                | `{...}`                              |
</details>

<details>
     <summary>
        <code>POST</code>
        <code><b>/api/expense-credits</b></code>
        <code>(create an expense credit)</code>
    </summary>

##### Parameters

> | name | type | data type | description |
> |------|------|-----------|-------------|
> | None | N/A  | N/A       | N/A         |

##### Responses

> | http code | content-type                      | response                             |
> |-----------|-----------------------------------|--------------------------------------|
> | `200`     | `application/json`                | `{...}`                              |
</details>

<details>
     <summary>
        <code>PUT</code>
        <code><b>/api/expense-credits/:id</b></code>
        <code>(update an expense credit)</code>
    </summary>

##### Parameters

> | name | type     | data type | description           |
> |------|----------|-----------|-----------------------|
> | id   | required | string    | The id of the expense |

##### Responses

> | http code | content-type                      | response                             |
> |-----------|-----------------------------------|--------------------------------------|
> | `200`     | `application/json`                | `{...}`                              |
</details>

<details>
     <summary>
        <code>DELETE</code>
        <code><b>/api/expense-credits/:id</b></code>
        <code>(delete an expense credit)</code>
    </summary>

##### Parameters

> | name | type     | data type | description           |
> |------|----------|-----------|-----------------------|
> | id   | required | string    | The id of the expense |

##### Responses

> | http code | content-type                      | response                             |
> |-----------|-----------------------------------|--------------------------------------|
> | `200`     | `application/json`                | `{...}`                              |
</details>

# Expense Comments
```
GET /api/expenses/:id/comments
POST /api/expenses/:id/comments

PUT /api/comment/:id
DELETE /api/comment/:id
```

# Groups
```
GET /api/groups
POST /api/groups
PUT /api/groups/:id
DELETE /api/groups/:id
```

# Group Members
```
GET /api/groups/:id/members
POST /api/groups/:id/members
DELETE /api/groups/:id/members
```

# Friends
```
GET /api/friends
POST /api/friends
DELETE /api/friends
```