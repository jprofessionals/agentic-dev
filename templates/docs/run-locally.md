# Run and verify locally

How to start the app, drive it and tell that it works. The agent runs these commands as written,
so fix this file in the same change that breaks a command.

## Before you start

- <runtime and version, and the services that must be running>
- <secrets the app needs, by name, and where they come from. Never write a value here.>

## Start

`<command>`

Ready when: <a log line, a port or a health URL that answers>

## Drive it

| To check | Do this | It works when |
| --- | --- | --- |
| <the main user flow> | <command, request or steps in the UI> | <what you see> |
| <a second flow> | <...> | <...> |

## Checks, fastest first

1. `<lint or type check>`
2. `<unit tests>`
3. `<integration tests, if used>`

## Stop and reset

`<command>`

Test data: <how to reset it>

## Known traps

- <a port that is often in use, a slow first start, a test that needs the VPN>
