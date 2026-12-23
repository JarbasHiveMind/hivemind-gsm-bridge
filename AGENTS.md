# AGENTS.md: hivemind-gsm-bridge

Connects a GSM/USB modem to a HiveMind mesh. An SMS to the SIM card goes to [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) as an utterance. The spoken reply goes back to the sender as SMS.

## Map

- `hivemind_gsm_bridge/__init__.py`: the `HiveMindGSMBridge` class.
- `hivemind_gsm_bridge/__main__.py`: the command line.
- `tests/`: `test_bridge.py` uses mocks, `test_identity.py` runs a real hivemind-core with a mock modem, `test_version_file.py` checks `version.py`.
- `docs/`: [index](docs/index.md), setup, reference.
- `Dockerfile`, `docker-compose.yml`: the container.

## Setup and test

```bash
uv venv
uv pip install -p .venv/bin/python --prerelease=allow -e ".[test]"
.venv/bin/python -m pytest tests/ -q
```

No test uses a real modem, so the tests do not prove SMS delivery.

## Rules

- `HiveMindGSMBridge.__init__` builds the client and does not connect. `connect_hivemind()` calls `connect()` one time. Do not call `run_forever()`: `connect()` starts the reconnect thread.
- The bridge gives its client an identity, by default `NodeIdentity(app_name="gsm-bridge")`.
- `connect()` gets a finite `handshake_max_retries`. The client default retries without end.
- Drop input that arrives before the connection is complete.
- Send the text of a `speak` reply without changes.
- hivemind-core owns the permissions of the client. Do not work around a denial.
- Reply handlers run on the thread of the HiveMind client, and `sendSms` blocks. The bridge has no asyncio loop.
- The `modem` property builds the modem, and `start()` opens it.

## Contributions

- Open a draft pull request into `dev`. Do not push to `dev` or `master`. Do not merge release pull requests.
- Use conventional commits. `feat:` is only for a change that a user sees.
- Do not edit `version.py` or `CHANGELOG.md`. The release workflow writes them.
- A regression test fails without the fix.
- Use floor pins and no lockfile. Do not add a GPL or AGPL dependency.
