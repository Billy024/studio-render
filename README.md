# studio-render

Scheduled render runner for a private project. It fetches the source with a read-only deploy key, renders, and
hands the results to the owner's admin using GitHub's OIDC token (no upload secrets).

Schedules: render poll every 15 minutes, heartbeat every 2 hours.

Logs here deliberately show only neutral progress: tool output stays on the runner, and nothing is uploaded as an
artifact. Public repositories get free GitHub Actions minutes, which is why this lives here.
