### Admin

| Description             | Type      | Route                                    |
| ----------------------- | --------- | ---------------------------------------- |
| Get Models              | `GET`     | `/api/admins/models`                     |
| Get Attributes          | `GET`     | `/api/admins/models/:name/attrs`         |
| Create User             | `POST`    | `/api/admins/models/users`               |
| Get All Users           | `GET`     | `/api/admins/models/users`               |
| Get User                | `GET`     | `/api/admins/models/users/:id`           |
| Update a User           | `PUT`     | `/api/admins/models/users/:id`           |
| Delete a User           | `DELETE`  | `/api/admins/models/users/:id`           |
| Create Thermal Bridge   | `POST`    | `/api/admins/models/thermal-bridges`     |
| Get All Thermal Bridges | `GET`     | `/api/admins/models/thermal-bridges`     |
| Update Thermal Bridge   | `PUT`     | `/api/admins/models/thermal-bridges/:id` |
| Delete Thermal Bridge   | `DELETE`  | `/api/admins/models/thermal-bridges/:id` |
| Create Material         | `POST`    | `/api/admins/models/materials`           |
| Get All Materials       | `GET`     | `/api/admins/models/materials`           |
| Update Material         | `PUT`     | `/api/admins/models/materials/:id`       |
| Delete Material         | `DELETE`  | `/api/admins/models/materials/:id`       |
| Create Location         | `POST`    | `/api/admins/models/locations`           |
| Get All Locations       | `GET`     | `/api/admins/models/locations`           |
| Update Location         | `PUT`     | `/api/admins/models/locations/:id`       |
| Delete Location         | `DELETE`  | `/api/admins/models/locations/:id`       |
| Create House            | `POST`    | `/api/admins/models/houses`              |
| Get All Houses          | `GET`     | `/api/admins/models/houses`              |
| Update House            | `PUT`     | `/api/admins/models/houses/:id`          |
| Delete House            | `DELETE`  | `/api/admins/models/houses/:id`          |
| Create House-Part       | `POST`    | `/api/admins/models/house-parts`         |
| Get All House's-Parts   | `GET`     | `/api/admins/models/house-parts`         |
| Update House-Part       | `PUT`     | `/api/admins/models/house-parts/:id`     |
| Delete House-Part       | `DELETE`  | `/api/admins/models/house-parts/:id`     |
| Create House-Detail     | `POST`    | `/api/admins/models/house-details`       |
| Get All House's-Details | `GET`     | `/api/admins/models/house-details`       |
| Update House-Detail     | `PUT`     | `/api/admins/models/house-details/:id`   |
| Delete House-Detail     | `DELETE`  | `/api/admins/models/house-details/:id`   |
| Create Heating-System   | `POST`    | `/api/admins/models/heating-systems`     |
| Get All Heating-Systems | `GET`     | `/api/admins/models/heating-systems`     |
| Update Heating-System   | `PUT`     | `/api/admins/models/heating-systems/:id` |
| Delete Heating-System   | `DELETE`  | `/api/admins/models/heating-systems/:id` |
| Create Default          | `POST`    | `/api/admins/models/defaults`            |
| Get All Defaults        | `GET`     | `/api/admins/models/defaults`            |
| Update Default          | `PUT`     | `/api/admins/models/defaults/:id`        |
| Delete Default          | `DELETE`  | `/api/admins/models/defaults/:id`        |

### Users

| Description     | Type   | Route                                  |
| --------------- | ------ | -------------------------------------- |
| Sign Up         | `POST` | `/api/users/auth/signup`               |
| Log In          | `GET`  | `/api/users/auth/login`                |
| Get User        | `GET`  | `/api/users`                           |
| Redirect User   | `GET`  | `/api/users/confirm/:verificationCode` |
| Regenerate Code | `GET`  | `/api/users/regenerateCode/:UsersId`   |
| Update User     | `PUT`  | `/api/users/:id`

### Houses

| Description                | Type     | Route                  |
| -------------------------- | -------- | ---------------------- |
| Create House               | `POST`   | `/api/houses/`         |
| Get House With Details     | `GET`    | `/api/houses/`         |
| Update a House             | `PUT`    | `/api/houses/:id`      |
| Delete a House             | `DELETE` | `/api/houses/:id`      |
| Get All User's Houses      | `GET`    | `/api/houses/user/:id` |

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