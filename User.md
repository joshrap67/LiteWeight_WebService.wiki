Any parentheticals are used for clarification of the key.

 
```
{
  "blocked": {
	...
	(username) string : string,
	...
  },
  "currentWorkout": (id) string,
  "exercises": {
	.........
    (id) string: {
      "defaultDetails": string,
      "defaultReps": int,
      "defaultSets": int,
      "defaultWeight": double,
      "exerciseName": string,
      "focuses": [
	    ...
        string,
	    ...
      ],
      "videoUrl": string,
      "workouts": {
	    ...
        (id) string: (name) string,
	    ...
      }
    },
	.........
  },
  "friendRequests": {
	...
	(username) string: {
              "icon": string,
              "seen": bool,
              "timeStamp": string
            },
	...
  },
  "friends": {
	...
	(username) string: {
              "confirmed": bool,
              "icon": string
            },
	...
  },
  "icon": string,
  "preferences": {
    "metric": bool,
    "private": bool,
    "updateDefaultWeightOnRestart": bool,
    "updateDefaultWeightOnSave": bool
  },
  "premiumToken": (nullable) string,
  "pushEndpointArn": string,
  "receivedWorkouts": {
	...
	(id) string: {
              "dateSent": string,
              "icon": string,
              "mostFrequentFocus": string,
              "seen": bool,
              "sender": string,
              "totalDays": int,
              "workoutName": string
            },
	...
  },
  "username": string,     **************** PRIMARY KEY ****************
  "workouts": {
    (workoutId) string: {
      "averageExercisesCompleted": double,
      "dateLast": string,
      "timesCompleted": int,
      "totalExercisesSum": int,
      "workoutName": string
    }
  },
  "workoutsSent": int
}
```