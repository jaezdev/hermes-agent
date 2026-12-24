# Maintaining this fork

The default branch preserves the upstream source. The `hermes/live` branch records deployments that passed the local checks.

Start changes from `origin/hermes/live`. Use `work/` branches for fixes and features, and `sync/` branches for merges of published stable releases from NousResearch. Include a regression test for each bug fix. Keep deployment settings, logs, user data and credentials outside the repository.

The deployment worker checks the exact candidate commit in an isolated checkout. It waits for the gateway to become idle and checks the running service before advancing `hermes/live`. Tags under `deploy/` identify successful deployments. Preserve published history when reverting a change.
