# Authproxycaller v0.2.56

## Changes

- Browser selection values are now passed in lowercase as `browser=chrome` or `browser=edge` in every generated URL and Companion App command.
- Existing TXT exports that contain uppercase browser values remain import-compatible.

## Verification

- JavaScript syntax checks and XML parsing succeeded.
- The complete automated test suite passed.
- The test container was rebuilt and verified healthy on port 18081 before publication.
