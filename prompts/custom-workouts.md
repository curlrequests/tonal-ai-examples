# Custom workouts on your Tonal

These need workout creation turned on in re:tone, and an assistant plan that allows tools that change things. The assistant should show you the workout and wait for your go-ahead before saving.

- **"Build a 30-minute upper body workout from movements I already do and put it on my Tonal for Thursday."**
  `get_workout_history` or `get_effort_analysis` for your usual movements, `find_tonal_movements` for exact names, `estimate_tonal_workout` to check the length, then `create_tonal_workout` with `schedule_dates`. A complete request is in [`custom-workout-request.json`](../examples/custom-workout-request.json).

- **"Make that workout harder: add a set to each lift and use eccentric mode on the presses."**
  `get_tonal_custom_workout`, then `update_tonal_workout`. Only works on workouts re:tone saved.

- **"Move Thursday's workout to Saturday."**
  `unschedule_tonal_workout`, then `schedule_tonal_workout`. Tonal's calendar uses UTC dates.

- **"Delete the workout you made yesterday."**
  `delete_tonal_workout` twice: the first call returns the workout and a confirmation code, the second (with the code) deletes it.

Loads: a `weight_lb` target is converted to a percentage of Tonal's suggested weight for you, at most 100% of it. Leave weights out to use Tonal's suggestion, or use `weight_percent` (for example 50 to 60 for warm-ups).
