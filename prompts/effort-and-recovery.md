# Effort and recovery

Tonal records more than weight and reps on every set: a struggling score from 0 to 1, reps in reserve estimated from bar speed, range of motion, power and time under tension. These prompts use those numbers.

- **"Which lifts am I leaving the most reps in reserve on?"**
  `get_effort_analysis`. Rows are per movement, with average struggling score and reps in reserve. See [the sample output](../examples/sample-tool-output/get_effort_analysis.json).

- **"Am I training close enough to failure to grow, or too close to recover?"**
  `get_effort_analysis`, then `get_workout_history` for frequency. Ask the assistant to use medians if a lift looks odd: the bar-speed estimate occasionally produces very large reps-in-reserve values on some movements.

- **"Which muscle groups have I trained least in the last 30 days?"**
  `get_training_summary` and `get_workout_history` for the window; the assistant groups volume by muscle.

- **"How much of my session time is actually under load?"**
  `get_workout_detail` on a few recent workouts (time under tension per set against total duration).

- **"Has my range of motion dropped on any lift as the weight went up?"**
  `get_effort_analysis` and `get_movement_progression` for that lift.
