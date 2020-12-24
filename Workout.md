Any parentheticals are used for clarification of the key.

```
{
  "creationDate": string,
  "creator": string,
  "currentDay": int,
  "currentWeek": int,
  "mostFrequentFocus": string,
  "routine": {
    ..........
    (week) string: {
      .....
      (day) string: {
	...
        (sort value) string: {
		"completed": bool,
		"details": string,
		"exerciseId": string,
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
  "workoutId": string,		**************** PRIMARY KEY ****************
  "workoutName": string
}
```