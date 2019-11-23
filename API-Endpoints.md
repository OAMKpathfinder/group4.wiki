### Users

| Description     | Type   | Route                                  |
| --------------- | ------ | -------------------------------------- |
| Sign Up         | `POST` | `/api/users/auth/signup`               |
| Log In          | `GET`  | `/api/users/auth/login`                |
| Get User        | `GET`  | `/api/users/:id`                       |
| Redirect User   | `GET`  | `/api/users/confirm/:verificationCode` |
| Regenerate Code | `GET`  | `/api/users/regenerateCode/:UsersId`   |


### Admin

| Description          | Type     | Route                      |
| -------------------- | -------- | -------------------------- |
| Create User          | `POST`   | `/api/admins/users`        |
| Get All Users        | `GET`    | `/api/admins/users`        |
| Get User             | `GET`    | `/api/admins/users/:id`    |
| Update a User        | `PUT`    | `/api/admins/users/:id`    |
| Delete a User        | `DELETE` | `/api/admins/users/:id`    |
| Get Models           | `GET`    | `/api/admins/models`       |
| Get Model Attributes | `GET`    | `/api/admins/models/:name` |

### Houses

| Description           | Type     | Route              |
| --------------------- | -------- | ------------------ |
| Create House          | `POST`   | `/api/houses/`     |
| Get House Details     | `GET`    | `/api/houses/`     |
| Update a House        | `PUT`    | `/api/houses/:id`  |
| Delete a House        | `DELETE` | `/api/houses/:id`  |
| Get All User's Houses | `GET`    | `/api/houses/:id`  |

### House-Details

| Description           | Type     | Route                     |
| --------------------- | -------- | ------------------------- |
| Get All House Details | `GET`    | `/api/houses-details/:id` |
| Add House Detail      | `POST`   | `/api/houses-details/:id` |
| Delete House Detail   | `DELETE` | `/api/houses-details/:id` |
| Update House Detail   | `UPDATE` | `/api/houses-details/:id` |     

### Thermal-Bridges

| Description             | Type     | Route                      |
| ----------------------- | -------- | -------------------------- |
| Get All Thermal Bridges | `GET`    | `/api/thermal-bridges/:id` |
| Add Thermal Bridge      | `POST`   | `/api/thermal-bridges/:id` |
| Delete Thermal Bridge   | `DELETE` | `/api/thermal-bridges/:id` |
| Update Thermal Bridge   | `UPDATE` | `/api/thermal-bridges/:id` |     


---

TBD - Rest of endpoints