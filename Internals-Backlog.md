<!-- solo:managed -->
# Backlog and the loop

The work of this project is kept as items in `docs/backlog/` (one file per item, with the conditions under `## Acceptance`).
The `solo` loop takes the ready items one by one: an implementation goes to a pull request, and `deskil solo merge` merges it only
when its conditions, the tests and the CI pass. An item that cannot be implemented goes back to `todo` with a failure record.

Configuration is in `.solo/config.toml`. Back to [Home](https://github.com/wtnb75/solotest/wiki/Home).
