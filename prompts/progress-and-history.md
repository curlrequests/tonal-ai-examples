# Progress and history

Questions about how your lifting has changed. The tools named after each prompt are the ones an assistant typically calls; it picks them itself.

- **"How has my bench press changed since the summer? Show it as a chart."**
  `search` (to find the exact movement name), then `get_movement_progression` with `movement_name: "Barbell Bench Press"`. Each row has the date, prescribed weight, peak weight within the set, an Epley estimated 1-rep max and the change from the previous session. See [the sample output](../examples/sample-tool-output/get_movement_progression.json).

- **"What were my personal records this month, and which ones were real strength gains rather than more volume?"**
  `get_personal_records`. Each record says which metric it is (`1rm`, volume and so on), so the assistant can separate the two.

- **"How many workouts have I done this year, and what was my best month?"**
  `get_training_summary` with a date range, then `get_workout_history` to group by month.

- **"My Strength Score barely moved this year. Did my lifts actually stall?"**
  `get_strength_score_history`, then `get_movement_progression` for your main lifts. An aggregate score and individual estimated 1-rep maxes often tell different stories.

- **"What did I lift last time I did this program's week 3?"**
  `get_program_progress`, then `get_workout_detail` for the matching workout.
