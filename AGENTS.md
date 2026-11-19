# Shop project rules

- Keep the app on Node + Express with JSON storage in `./data` (atomic writes) and an adapter-friendly path for Upstash Redis. It must run cleanly on Render's free tier: no new native dependencies, no build step, and no background workers that require a paid plan.
- Target international customers in USD. All prices, costs, totals, and displayed currency are USD ($). Do not add ETB or Ethiopia-specific flows.
- Never add fake reviews, fake scarcity timers, or invented product specs. Use only supplier-provided facts, and mark unknown values honestly.
- Never touch secrets or commit `.env` files. Do not print, copy, or persist API keys. Use environment variables only.
- Always ask the user before running shell commands. Do not run `npm install`, `node`, `git`, deploy, or any other shell command without explicit approval.
