```javascript
{
  entities: {
    users:{
       bill:{
         routines: [],
         _id: "5e2a79c88fbdc9103b756ef6",
         username: "bill"
         email: "bill.garrison@me1.com",
         birthDate: "1990-06-05T00:00:00.000Z",
         weightStart: 230
         weightCur: 231
         height: 76
         sex: "M"
         avatarUrl: "https://s3-valid-url-for-profile-picture.com",
         iat: 1580944885,
         exp: 1580948485
       }
    },
    routines: {},
    meals: [
         0: {
           _id: "5e3b14d5a93debbbe9f942e4", 
           title: "Almond Joy Brownies", 
           photoUrl: "https://spoonacular.com/recipeImages/718402-312x231.jpg",
           imageType: "jpg",
           calories: 301,
           protein: "2g",
           fat: "15g",
           carbs: "42g"
         },
         ...
         9: {
           _id: "5e3b14d5a93debbbe9f942da", 
           title: "Almost No Bake Turtle Cheesecake", 
           photoUrl: "https://spoonacular.com/recipeImages/693785-312x231.jpg", 
           imageType: "jpg", 
           calories: 590, 
           …
          }
    ],
    muscleGroups: {
      Chest: {
        _id: "5e29fcb438143f21527be476",
        apiId: 11,
        name: "Chest"
      },
      Abs: {_id: "5e29fcb438143f21527be47b", apiId: 10, name: "Abs"},
      Calves: {_id: "5e29fcb438143f21527be479", apiId: 14, name: "Calves"},
      Shoulders: {_id: "5e29fcb438143f21527be478", apiId: 13, name: "Shoulders"},
      Legs: {_id: "5e29fcb438143f21527be47a", apiId: 9, name: "Legs"},
      Arms: {_id: "5e29fcb438143f21527be475", apiId: 8, name: "Arms"},
      Back: {_id: "5e29fcb438143f21527be477", apiId: 12, name: "Back"}
    },
    exercises: [
      0: {
        muscles: [],
        numReps: [],
        _id: "5e3a1b78d0e10344c067364a",
        muscleGroup: "5e29fcb438143f21527be475",
        name: "alternate hammer curl"
      },
      1: {muscles: Array(0), numReps: Array(0), _id: "5e3a1b78d0e10344c067364b", ...},
      ...
      35: {muscles: Array(0), numReps: Array(0), _id: "5e3a1b78d0e10344c067364b", ...}
    ]
  },
  session: {
    isAuthenticated: true,
    user: {
      routines: [],
      _id: "5e2a79c88fbdc9103b756ef6",
      username: "bill"
      email: "bill.garrison@me1.com",
      birthDate: "1990-06-05T00:00:00.000Z",
      weightStart: 230
      weightCur: 231
      height: 76
      sex: "M"
      avatarUrl: "https://s3-valid-url-for-profile-picture.com",
      iat: 1580944885,
      exp: 1580948485
    }
  },
  errors: {
    session: {}
  },
  ui: {
    filters: {
      currentStep: 2
    },
    modal: "bodyUI",
    newRoutinedata: {
      2020-02-15: {
        meals: {
          '5e3b14d5a93debbbe9f942e4': 2
          '5e3b14d5a93debbbe9f942d8': 1
        }, 
        workouts: {…}
      },
      2020-02-16: {meals: {…}, workouts: {…}},
      2020-02-17: {meals: {…}, workouts: {…}},
      2020-02-18: {meals: {…}, workouts: {…}},
      2020-02-19: {meals: {…}, workouts: {…}},
      2020-02-20: {meals: {…}, workouts: {…}},
      2020-02-21: {meals: {…}, workouts: {…}}
    }
  },
  _persist: {
    version: -1,
    rehydrated: true  
  }
  
}