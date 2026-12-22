# Reference

<!-- agent-hint
covers: command options, message flow, limits, use from Python
source: hivemind_gsm_bridge/__init__.py, hivemind_gsm_bridge/__main__.py
generated: none
verify: ! grep -oE -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" docs/reference.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_gsm_bridge/__main__.py | tr -d "\"") | grep .
see: setup.md, index.md
-->

This page lists the options of `hivemind-gsm-bridge` and what the bridge does with each SMS.

## Options

The output of `hivemind-gsm-bridge --help`:

```text
Usage: hivemind-gsm-bridge [OPTIONS]

  Bridge a GSM/USB modem's SMS to a HiveMind node.

Options:
  --port TEXT              serial device the GSM modem is attached to, e.g.
                           /dev/ttyUSB0  [required]
  --baud INTEGER           serial baud rate for the modem (default 115200)
  --sim-pin TEXT           SIM card PIN, if required
  --access-key TEXT        HiveMind access key (default: from identity file)
  --password TEXT          HiveMind password (default: from identity file)
  --host TEXT              HiveMind host, e.g. ws://127.0.0.1 (default: from
                           identity file)
  --hivemind-port INTEGER  HiveMind port (default: 5678)
  --site-id TEXT           this bridge's HiveMind site id
  --self-signed            accept self-signed SSL certificates
  --lang TEXT              utterance language
  --help                   Show this message and exit.
```

`--site-id` defaults to `gsm` and `--lang` to `en-us`. A `--host` without `ws://` or `wss://` gets `ws://`. `--self-signed` accepts a self-signed certificate on a `wss://` server.

## Message flow

For each SMS, the bridge sends one `recognizer_loop:utterance` message:

| Field | Value |
| :--- | :--- |
| `data.utterances` | the text |
| `data.lang` | the value of `--lang` |
| `context.session.session_id` | `gsm-<sender number>` |
| `context.platform`, `context.source` | the name of the bridge |
| more context | `from_number`, `user.phone_number` |

It sends the `utterance` of each `speak` reply, without changes, to the phone number in the context of the reply.

The code also has a fixed reply, `I don't know how to answer that`, for the topic `hive.complete_intent_failure`. Nothing sends that topic ([issue 12](https://github.com/JarbasHiveMind/hivemind-gsm-bridge/issues/12)).

## Limits

- It ignores an SMS with no text or no sender number.
- It has no list of allowed senders.
- An SMS that arrives before the connection to hivemind-core is complete is dropped.

## Use from Python

`HiveMindGSMBridge` in `hivemind_gsm_bridge` takes the same settings as the command. `handshake_max_retries` (default 10) is only a parameter of the class. You can pass your own `client`, a `HiveMessageBusClient`.

## Tests

```bash
uv pip install --prerelease=allow -e ".[test]"
pytest tests/
```

The tests replace the modem and `HiveMessageBusClient` with mocks. They do not exercise a real modem or a running hivemind-core.

---

[← Prev](setup.md) · [Home](index.md)
