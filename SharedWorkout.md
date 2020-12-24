Any parentheticals are used for clarification of the key.

```
{
  "creator": string,
  "exercises": {
    (exercise name) string: {
      "focuses": [
	...
        string
	...
      ],
      "videoUrl": string
    },
  },
  "routine": {
    ..........
    (week) string: {
      .....
      (day) string: {
	...
        (sort value) string: {
		"details": string,
		"exerciseName": string,
		"reps": int,
		"sets": int,
		"weight": double
	},
	...
      },
      .....
    },
    ..........
  },
  "sharedWorkoutId": string,		**************** PRIMARY KEY ****************
  "workoutName": string
}
```