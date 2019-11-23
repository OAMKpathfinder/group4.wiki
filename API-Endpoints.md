### Users

| Description | Type   | Route             |
| ----------- | ------ | ----------------- |
| Sign Up     | `POST` | `/api/users/auth` |
| Sign In     | `GET`  | `/api/users/auth` |
| Get Data    | `GET`  | `/api/users/:id`  |

### Admin

| Description   | Type     | Route                   |
| ------------- | -------- | ----------------------- |
| Create User   | `POST`   | `/api/admins/users`     |
| Get All Users | `GET`    | `/api/admins/users`     |
| Get User By Id | `GET`   | `/api/admins/users/:id` |
| Update a User | `PUT`    | `/api/admins/users/:id` |
| Delete a User | `DELETE` | `/api/admins/users/:id` |
| Get Models    | `GET`    | `/api/admins/models`    |
| Get Model Attributes | `GET` | `/api/admins/models/:name` |

### Houses

| Description    | Type     | Route                   |
| -------------- | -------- | ----------------------- |
| Create House   | `POST`   | `/api/houses/`          |
| Update a House | `PUT`    | `/api/houses/:id`       |
| Delete a House | `DELETE` | `/api/houses/:id`       |

---

TBD - Rest of endpoints