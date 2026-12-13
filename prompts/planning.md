# Planning the next block

The assistant reads your history first, then plans. Ask it to show the plan before saving anything.

- **"Plan my first four weeks of 2027 from my 2026 numbers."**
  `get_training_summary`, `get_movement_progression` for your main lifts and `get_effort_analysis`. A good answer names the lifts that stalled and the ones with room to push.

- **"I have three 40-minute sessions a week. Split my training so every muscle group gets hit twice."**
  `get_workout_history` to see what you already do, then `find_tonal_movements` for exact names.

- **"I'm coming back after two weeks off. How much should I drop the weight?"**
  `get_data_freshness` and `get_movement_progression` for the lifts you plan to do.

- **"Which program should I run next, given what I've finished?"**
  `get_program_progress`.
