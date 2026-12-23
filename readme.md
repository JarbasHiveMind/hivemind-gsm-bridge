# HiveMind GSM Bridge

<!-- agent-hint
covers: what the bridge does, install, quickstart
source: hivemind_gsm_bridge/__init__.py, hivemind_gsm_bridge/__main__.py, pyproject.toml
generated: none
verify: ! grep -oE -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" readme.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_gsm_bridge/__main__.py | tr -d "\"") | grep .
see: docs/index.md, docs/setup.md, docs/reference.md
-->

Connects a GSM/USB modem to a HiveMind mesh. An SMS to the SIM card goes to [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) as an utterance. The spoken reply goes back to the sender as SMS.

> **Warning:** the bridge has no list of allowed numbers. Each SMS to the SIM card goes to your assistant. Each reply is an SMS on your SIM plan.

## Install

Python 3.10 or later is necessary.

```bash
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow hivemind-gsm-bridge
```

With pip, use `pip install --pre -U hivemind-gsm-bridge`. The prerelease option is necessary. Without it, you get the stable release `0.1.0`, which can wait without end for a server that does not answer.

## Quickstart

You need these items:

- a running hivemind-core with an agent behind it. With no agent, an SMS gets no reply.
- a USB GSM modem that takes AT commands.
- a SIM card with SMS.

On the machine of hivemind-core, register the bridge. `add-client` prints the node ID, the access key and the password. The client can send nothing until you allow the message type:

```bash
hivemind-core add-client --name gsm
hivemind-core allow-msg recognizer_loop:utterance <node-id>
```

On the machine of the bridge, store the credentials and start the bridge:

```bash
hivemind-client --app gsm-bridge set-identity --key <access-key> --password <password> --host ws://<server-address>
hivemind-gsm-bridge \
  --port /dev/ttyUSB2
```

The log shows `== connected to HiveMind` and then `== listening on GSM modem`. Send an SMS to the number of the SIM card.

## Documentation

| Page | Contents |
| :--- | :--- |
| [Setup](docs/setup.md) | Modem, registration, identity, Docker, troubleshooting |
| [Reference](docs/reference.md) | Options, identity values, message flow, limits |

Apache-2.0, see [LICENSE](LICENSE).
