# Tonal + Claude and ChatGPT: prompts, examples and tool reference

Practical prompts and real tool outputs for asking Claude, ChatGPT or any MCP client about your Tonal training history, and for having them build custom Tonal workouts.

Everything here uses [re:tone](https://www.retone.fit/?utm_source=github&utm_medium=referral&utm_campaign=tonal-ai-examples), a hosted MCP server that syncs your Tonal account and gives AI assistants read access to your full history. re:tone is an independent product and is not affiliated with Tonal. This repository contains no server code; it documents how to use the hosted server.

## What you can ask

A few questions that work well (more in [`prompts/`](prompts/)):

- "How has my bench press changed since the summer? Show it as a chart."
- "Which muscle groups have I trained least in the last 30 days?"
- "Which lifts am I leaving the most reps in reserve on?"
- "Plan my first four weeks of 2027 from my 2026 numbers."
- "Build a 30-minute upper body workout from movements I already do and put it on my Tonal for Thursday."

The assistant answers from your actual sets: weights, reps, Tonal's struggling score, reps in reserve estimated from bar speed, range of motion, power, time under tension and Strength Score history, back to your first workout.

## Connect

You need a re:tone account with your Tonal connected, and Agent Access ($5 a month; a 7-day free trial with no card for people who haven't had one). The step-by-step guide is at [retone.fit/guides/connect-tonal-to-chatgpt-or-claude](https://www.retone.fit/guides/connect-tonal-to-chatgpt-or-claude).

**Claude:** re:tone is listed in Claude's connector directory at [claude.ai/directory/retone](https://claude.ai/directory/retone). Connect it there and sign in with your re:tone account. You can also add it as a custom connector with the URL from re:tone's Agent Access window.

**ChatGPT:** add re:tone as a custom connector with the URL from re:tone's Agent Access window. Reading works on more plans than writing; creating workouts needs a plan that allows tools that change things (Business, Enterprise and Edu at the time of writing).

**Other MCP clients** (Cursor, Claude Desktop config, your own agent): the server is at `https://mcp.retone.fit/mcp` (Streamable HTTP) and signs in with OAuth, or with a personal API key from re:tone. See [`examples/mcp-client-config.md`](examples/mcp-client-config.md).

## The tools

22 tools. 17 only read; 5 can change workouts on your Tonal and only work after you turn on workout creation in re:tone. Full names, descriptions and input schemas, as the server lists them, are in [`examples/tools.json`](examples/tools.json).

| Tool | Reads or writes | What it's for |
|---|---|---|
| `search`, `fetch`, `fetch_page` | Reads | Find and open workouts, movements, records, programs and scores by text |
| `get_training_summary` | Reads | Totals for a date range: workouts, volume, duration, reps, streaks, Strength Score |
| `get_workout_history` | Reads | Workout list with per-workout totals |
| `get_workout_detail` | Reads | One workout, set by set, with Tonal's per-set metrics |
| `get_movement_progression` | Reads | One movement over time: weight, volume, estimated 1-rep max and its change |
| `get_personal_records` | Reads | Personal records with the metric that set them |
| `get_strength_score_history` | Reads | Tonal Strength Score over time |
| `get_program_progress` | Reads | Tonal program completion |
| `get_effort_analysis` | Reads | Struggling score, reps in reserve, range of motion, power and time under tension by movement |
| `get_training_insights` | Reads | Patterns in frequency, volume, completion and effort |
| `get_data_freshness` | Reads | When the data was last synced |
| `find_tonal_movements` | Reads | Search Tonal's exercise library for exact movement names |
| `estimate_tonal_workout` | Reads | Check a planned workout's length and loads without saving it |
| `list_tonal_custom_workouts`, `get_tonal_custom_workout` | Reads | Your saved custom workouts |
| `create_tonal_workout` | Writes | Save a custom workout, optionally on your Tonal calendar |
| `update_tonal_workout`, `delete_tonal_workout` | Writes | Change or delete a workout re:tone saved |
| `schedule_tonal_workout`, `unschedule_tonal_workout` | Writes | Add a workout to, or take one off, your Tonal calendar |

## Safety rules the server enforces

- Workout creation is off until you turn it on in re:tone.
- re:tone only edits, deletes or unschedules workouts it saved. Workouts you built in the Tonal app, and Tonal's own workouts, are refused.
- Deleting takes two calls: the first only returns the workout and a short-lived confirmation code; nothing is removed until the code comes back.
- Target weights are converted to a percentage of Tonal's own suggested weight for you, capped at 100% of that suggestion. Review a new workout on your Tonal before you lift.
- re:tone never stores your Tonal password. It trades it once for a sign-in pass, and you can disconnect at any time.

## Examples in this repository

- [`examples/sample-tool-output/`](examples/sample-tool-output/): real responses from the hosted server for a demo account with made-up workouts. Your numbers will differ.
- [`examples/custom-workout-request.json`](examples/custom-workout-request.json): a complete `create_tonal_workout` request, in the server's input format.
- [`examples/mcp-client-config.md`](examples/mcp-client-config.md): connection settings for MCP clients.

## Other ways to get your Tonal data

- [ToneGet](https://github.com/curlrequests/toneget): export your Tonal workout history to a file.
- re:tone's [comparison of Tonal MCP servers](https://www.retone.fit/guides/tonal-mcp-servers-compared) covers the self-hosted open-source options.

## License

Prompts, examples and documentation in this repository: [MIT](LICENSE). "Tonal" is a trademark of Tonal Systems, Inc., used here only to describe compatibility.
