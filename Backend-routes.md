**HTML**
---
* `GET / StaticPagesController#root`
**API Endpoints**
---

**`users`**
* `POST /api/users/register - sign up the user`
* `GET /api/users/login - logs in the user`
* `GET /api/users/:username - get the user information`
* `POST /api/users/:username/update - update the user information`


**`exercises`**
* `POST /api/exercises/ - create an exercise`
* `GET /api/exercises/muscleGroups/:muscleGroupId - get all available exercises for a muscle group`
* `GET /api/exercises/muscle/:muscleId - get all available exercises for a muscle`

**`muscleGroups`**
* `GET /api/muscleGroups/ - get all muscle groups`

**`meals`**
* `GET /api/meals - get all available meals`
* `POST /api/meals - create a customized meal by the user`
* `GET /api/meals/user/:user_id - get all user's meals`

**`routines`**
* `POST /api/routines/ - create a new routine`
* `GET /api/routines/user/:user_id - get user routine`
* `GET /api/routines/sample/ - get all sample routines`

**`workouts`**
* `GET /api/workouts/ - get all available workouts`
* `GET /api/workouts/user/:user_id - get all user's workouts `