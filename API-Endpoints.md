### Admin

| Description             | Type      | Route                             |
| ----------------------- | --------- | --------------------------------- |
| Get Models              | `GET`     | `/api/admins/models`              |
| Get Attributes          | `GET`     | `/api/admins/models/:name/attrs`  |
| Create User             | `POST`    | `/api/admins/users`               |
| Get All Users           | `GET`     | `/api/admins/users`               |
| Get User                | `GET`     | `/api/admins/users/:id`           |
| Update a User           | `PUT`     | `/api/admins/users/:id`           |
| Delete a User           | `DELETE`  | `/api/admins/users/:id`           |
| Create Thermal Bridge   | `POST`    | `/api/admins/thermal-bridges`     |
| Get All Thermal Bridges | `GET`     | `/api/admins/thermal-bridges`     |
| Update Thermal Bridge   | `PUT`     | `/api/admins/thermal-bridges/:id` |
| Delete Thermal Bridge   | `DELETE`  | `/api/admins/thermal-bridges/:id` |
| Create Material         | `POST`    | `/api/admins/materials`           |
| Get All Materials       | `GET`     | `/api/admins/materials`           |
| Update Material         | `PUT`     | `/api/admins/materials/:id`       |
| Delete Material         | `DELETE`  | `/api/admins/materials/:id`       |
| Create Location         | `POST`    | `/api/admins/locations`           |
| Get All Locations       | `GET`     | `/api/admins/locations`           |
| Update Location         | `PUT`     | `/api/admins/locations/:id`       |
| Delete Location         | `DELETE`  | `/api/admins/locations/:id`       |
| Create House            | `POST`    | `/api/admins/houses`              |
| Get All Houses          | `GET`     | `/api/admins/houses`              |
| Update House            | `PUT`     | `/api/admins/houses/:id`          |
| Delete House            | `DELETE`  | `/api/admins/houses/:id`          |
| Create House-Part       | `POST`    | `/api/admins/house-parts`         |
| Get All House's-Parts   | `GET`     | `/api/admins/house-parts`         |
| Update House-Part       | `PUT`     | `/api/admins/house-parts/:id`     |
| Delete House-Part       | `DELETE`  | `/api/admins/house-parts/:id`     |
| Create House-Detail     | `POST`    | `/api/admins/house-details`       |
| Get All House's-Details | `GET`     | `/api/admins/house-details`       |
| Update House-Detail     | `PUT`     | `/api/admins/house-details/:id`   |
| Delete House-Detail     | `DELETE`  | `/api/admins/house-details/:id`   |
| Create Heating-System   | `POST`    | `/api/admins/heating-systems`     |
| Get All Heating-Systems | `GET`     | `/api/admins/heating-systems`     |
| Update Heating-System   | `PUT`     | `/api/admins/heating-systems/:id` |
| Delete Heating-System   | `DELETE`  | `/api/admins/heating-systems/:id` |
| Create Default          | `POST`    | `/api/admins/defaults`            |
| Get All Defaults        | `GET`     | `/api/admins/defaults`            |
| Update Default          | `PUT`     | `/api/admins/defaults/:id`        |
| Delete Default          | `DELETE`  | `/api/admins/defaults/:id`        |

### Users

| Description     | Type   | Route                                  |
| --------------- | ------ | -------------------------------------- |
| Sign Up         | `POST` | `/api/users/auth/signup`               |
| Log In          | `GET`  | `/api/users/auth/login`                |
| Get User        | `GET`  | `/api/users/:id`                       |
| Redirect User   | `GET`  | `/api/users/confirm/:verificationCode` |
| Regenerate Code | `GET`  | `/api/users/regenerateCode/:UsersId`   |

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