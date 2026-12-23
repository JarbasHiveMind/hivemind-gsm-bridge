# HiveMind GSM Bridge

<!-- agent-hint
covers: reading order
source: hivemind_gsm_bridge/__init__.py, hivemind_gsm_bridge/__main__.py, pyproject.toml
generated: none
verify: ! grep -oE -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" docs/index.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_gsm_bridge/__main__.py | tr -d "\"") | grep .
see: setup.md, reference.md, ../readme.md
-->

Talk to your HiveMind assistant by SMS.

```mermaid
flowchart LR
  P[Phone] -- SMS --> B[hivemind-gsm-bridge]
  B -- recognizer_loop:utterance --> C[hivemind-core]
  C <--> A[Agent]
  C -- speak --> B
  B -- SMS --> P
```

## Quickstart

On the machine of hivemind-core:

```bash
hivemind-core add-client --name gsm
hivemind-core allow-msg recognizer_loop:utterance <node-id>
```

On the machine of the bridge:

```bash
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow hivemind-gsm-bridge
hivemind-client --app gsm-bridge set-identity --key <access-key> --password <password> --host ws://<server-address>
hivemind-gsm-bridge \
  --port /dev/ttyUSB2
```

hivemind-core needs an agent behind it, or an SMS gets no reply. [Setup](setup.md) gives each step.

## Pages

| Page | What you get |
| :--- | :--- |
| [Setup](setup.md) | A running bridge, and the fix for each usual error |
| [Reference](reference.md) | Each option, what the bridge sends, what it ignores |
