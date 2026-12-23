# Reference

<!-- agent-hint
covers: command options, identity values, message flow, limits, use from Python, tests
source: hivemind_gsm_bridge/__init__.py, hivemind_gsm_bridge/__main__.py, pyproject.toml, tests/test_bridge.py, tests/test_identity.py
generated: none
verify: ! grep -oE -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" docs/reference.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_gsm_bridge/__main__.py | tr -d "\"") | grep .
see: setup.md, index.md
-->

This page lists the options of `hivemind-gsm-bridge` and what the bridge does with each SMS.

## Options

`hivemind-gsm-bridge --help` prints the same options.

| Option | Default | Meaning |
| :--- | :--- | :--- |
| `--port` | required | serial device of the GSM modem |
| `--baud` | `115200` | serial speed of the modem |
| `--sim-pin` | none | PIN of the SIM card |
| `--access-key` | identity file | HiveMind access key |
| `--password` | identity file | HiveMind password |
| `--host` | identity file | address of hivemind-core |
| `--hivemind-port` | `5678` | network port of hivemind-core |
| `--site-id` | `gsm` | site id of this bridge |
| `--self-signed` | off | accept a self-signed certificate on a `wss://` server |
| `--lang` | `en-us` | language of the utterances |

The command adds `ws://` to a `--host` that does not start with `ws://` or `wss://`.

## Identity values

The bridge uses the identity of the application `gsm-bridge`, in `~/.config/hivemind/gsm-bridge/_identity.json`. [Setup](setup.md) tells when it reads the shared file.

| Key in the file | Use |
| :--- | :--- |
| `access_key` | used when you give no `--access-key` |
| `password` | used when you give no `--password` |
| `default_master` | used when you give no `--host` |
| `default_port` | not used, `--hivemind-port` always applies |
| `site_id` | not used, `--site-id` applies |

## Message flow

For each SMS, the bridge sends one `recognizer_loop:utterance` message:

| Field | Value |
| :--- | :--- |
| `data.utterances` | the text |
| `data.lang` | the value of `--lang` |
| `context.session.session_id` | `gsm-<sender number>` |
| `context.session.site_id` | the value of `--site-id` |
| `context.source`, `context.platform` | `HiveMindGSMBridgeV0.1` |
| `context.destination` | `HiveMind` |
| `context.from_number`, `context.user.phone_number` | the sender number |

For each `speak` message with a `from_number` in its context, the bridge sends the `utterance` to that number. It does not change the text. Two `speak` replies give two sends.

The code also has a fixed reply, `I don't know how to answer that`, for the topic `hive.complete_intent_failure`. hivemind-core does not send that topic ([issue 12](https://github.com/JarbasHiveMind/hivemind-gsm-bridge/issues/12)).

## Limits

- The bridge has no list of allowed senders.
- It ignores an SMS with no text or no sender number.
- It does not ask the modem for SMS that arrived before the start.
- It has no queue. It does not send again an SMS that arrives while the connection to hivemind-core is down.

## Use from Python

`HiveMindGSMBridge`, in the module `hivemind_gsm_bridge`, takes these arguments:

- `serial_port`, `baudrate`, `sim_pin`
- `key`, `password`, `host`, `port`, `self_signed`
- `lang`, `site_id`
- `handshake_max_retries`, default 10
- `client`, `identity`, `modem`, by keyword only

`client` is a `HiveMessageBusClient` that you make. `identity` is a `NodeIdentity`, and the default is the identity of `gsm-bridge`. `modem` is a `gsmmodem.modem.GsmModem` that you make. The bridge does not set the SMS callback of this modem. Set `modem.smsReceivedCallback = bridge.handle_incoming_sms` before you call `start()`, or the bridge gets no SMS. Call `start()` to connect and listen, and `stop()` to close. An SMS that reaches `handle_incoming_sms()` before `connect_hivemind()` completes is dropped.

## Tests

In a checkout of the repository:

```bash
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow -e ".[test]"
pytest tests/
```

`tests/test_bridge.py` replaces the modem and the client with mocks. `tests/test_identity.py` runs a real hivemind-core on a loopback port, with a mock modem. No test uses a real modem.

---

[← Prev](setup.md) · [Home](index.md)
