# `Exercises`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
|muscleGroup|ObjectId|not null|
|user|ObjectId||
|muscles|ObjectId||
| `name`     |String| not null|
| `description`      | String      |  |
| `numSets` | Number      | not null |
|`numReps`|Number||
|`restTime`|Number||
|`interval`|Number||
* muscleGroup references `MuscleGroups`
* user references `Users`
* muscles references `Muscles`

# `Meals`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
|`title`|String|not null|
| `description`      |String||
| `calories`      | Number |  not null |
|`protein`|String|not null|
|`fat`|String|not null|
|`carbs`|String|not null|
|`photoUrl`|String||
|`prepTime`|Number||
|`user`|ObjectId||
* user references `Users`

# `Muscles`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
|`exercises`|ObjectId||
| `name`      |String| not null|
| `apiId`      | Number | not null|
| `created_at` |datetime|not null|
| `modified_at` |datetime|not null|
* `exercises` references `Exercises`

# `MuscleGroups`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| `name`      |String| not null|
| `apiId`   |Number| not null|

# `Routines`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
|`startDate`|Date|not null|
|`endDate`|Date|not null|
| `user` |ObjectId| not null|
* `user` references `Users`

# `Users`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| `username`  |String| not null, unique case insensitive|
| `email` | String      | not null, unique case insensitive |
|`password`|String|not null|
|`date`|Date||
|`birthDate`|Date|not null|
|`weightStart`|Number|not null|
|`weightCur`|Number|not null|
|`weightGoal`|Number||
|`height`|Number|not null|
|`sex`|String|not null|
|`goalPath`|Number||
|`routines`|ObjectId||
|`avatarUrl`|String||
* `routines` references `Routines`

# `UserMeals`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
|`day`|ObjectId|not null|
|`meal`|ObejctId|not null|
| `timeStamp` |Date||
* `day` references `Days`

# `UserWorkout`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
|`day`|ObjectId|not null|
|`startTime`|Date|not null|
| `endTime` |Date|not null|
|`workout`|ObjectId||
* `day` references `Days`
* `workout` references `Workouts`

# `Workouts`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
|`name`|String|not null|
|`description`|String|not null|
| `user` |ObjectId||
|`timeStamp`|Date|not null|
* `workout` references `Workouts`

# `Days`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| `routine`      |ObjectId| not null|
| `date`   |Date| not null|
* `routine` references `Routines`