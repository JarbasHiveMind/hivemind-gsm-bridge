# Setup

<!-- agent-hint
covers: install, registration, modem, identity, Docker, troubleshooting
source: hivemind_gsm_bridge/__init__.py, hivemind_gsm_bridge/__main__.py, pyproject.toml, Dockerfile, docker-compose.yml
generated: none
verify: ! grep -oE -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" docs/setup.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_gsm_bridge/__main__.py | tr -d "\"") | grep .
see: reference.md, index.md
-->

This page takes you from nothing to a reply on your phone.

## 1. Install the bridge

```bash
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow hivemind-gsm-bridge
```

The install also gives you the `hivemind-client` command.

## 2. Register the bridge on hivemind-core

hivemind-core needs an agent behind it. With no agent, an SMS gets no reply. On the machine of hivemind-core:

```bash
hivemind-core add-client --name gsm
hivemind-core allow-msg recognizer_loop:utterance <node-id>
```

`add-client` prints the node ID, the access key and the password. The client starts with no allowed message type, so hivemind-core denies each message. The bridge sends one type, `recognizer_loop:utterance`. The replies need no `allow-msg`.

## 3. Connect the modem

The bridge needs a modem that takes AT commands on a serial port. Examples of this class of hardware are Huawei E169, E220 and E3131 USB sticks, and SIM800 and SIM900 modules. No test in this repository uses a real modem.

Put a SIM card with SMS in the modem and connect the modem. Then list the devices:

```bash
dmesg | tail -20
ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
```

Many modems make more than one serial device. The AT command port answers `OK` when you type `AT`. Use `minicom` to find it:

```bash
sudo apt install minicom
minicom -D /dev/ttyUSB2 -b 115200
```

Give this device to `--port`. Some USB sticks start as a storage device and need `usb_modeswitch` before the serial devices appear. Your user needs permission to open the device.

## 4. Store the identity

On the machine of the bridge:

```bash
hivemind-client --app gsm-bridge set-identity --key <access-key> --password <password> --host ws://<server-address>
```

The command ends with `identity saved:` and the path of the file, `~/.config/hivemind/gsm-bridge/_identity.json`.

You can skip this step and give `--access-key`, `--password` and `--host` to the bridge. The bridge then keeps its keys in `~/.config/hivemind/gsm-bridge/`.

One case is different. The bridge can have no identity file of its own while the shared `~/.config/hivemind/_identity.json` exists. The bridge then uses the shared file and logs a warning. The other programs that use this file present the same identity as the bridge. If you give the bridge its own file later, its key changes. Run `hivemind-core reset-noise-pin <node-id>` on the server after that.

To run two bridges on one machine, give each one its own `XDG_CONFIG_HOME`, for `set-identity` and for the bridge. `--site-id` does not separate identities.

## 5. Run the bridge

```bash
hivemind-gsm-bridge \
  --port /dev/ttyUSB2
```

Then send an SMS to the number of the SIM card. The reply of the assistant arrives on your phone.

- The network port of hivemind-core is `--hivemind-port`, default 5678. The bridge does not use the port in the identity file.
- `--baud` sets the serial speed, default 115200.
- `--sim-pin` gives the PIN of the SIM card.

The bridge connects to hivemind-core first and opens the modem after that. So a wrong `--port` gives a serial error after the `== connected to HiveMind` line. After it connects, the bridge always logs a warning about `allow-msg`. The warning alone does not show an error.

## Run with Docker

The image comes from a checkout:

```bash
git clone https://github.com/JarbasHiveMind/hivemind-gsm-bridge
cd hivemind-gsm-bridge
docker build -t hivemind-gsm-bridge .
docker run --rm --device=/dev/ttyUSB2 \
  -v hivemind-gsm-bridge:/root/.config/hivemind \
  -e GSM_PORT=/dev/ttyUSB2 \
  -e HIVEMIND_HOST=ws://<server-address> \
  -e HIVEMIND_ACCESS_KEY=<access-key> \
  -e HIVEMIND_PASSWORD=<password> \
  hivemind-gsm-bridge
```

The volume is necessary. It keeps the key of the bridge. Without it, each container that you create makes a different key, and hivemind-core refuses it.

The image reads these variables:

| Variable | Default in the image |
| :--- | :--- |
| `GSM_PORT` | `/dev/ttyUSB0` |
| `GSM_BAUD` | `115200` |
| `SIM_PIN` | empty |
| `HIVEMIND_HOST` | `ws://127.0.0.1` |
| `HIVEMIND_PORT` | `5678` |
| `HIVEMIND_ACCESS_KEY` | empty |
| `HIVEMIND_PASSWORD` | empty |
| `HIVEMIND_SITE_ID` | `gsm` |
| `HIVEMIND_LANG` | `en-us` |
| `EXTRA_ARGS` | empty, more options of the command |

`docker-compose.yml` uses `ws://hivemind-core` as the default host. It has no volume and does not set `EXTRA_ARGS`. Add the volume before you use it:

```yaml
services:
  hivemind-gsm-bridge:
    volumes:
      - identity:/root/.config/hivemind

volumes:
  identity:
```

Put `HIVEMIND_ACCESS_KEY` and `HIVEMIND_PASSWORD` in a `.env` file next to `docker-compose.yml`. Then run `docker compose up`.

## Troubleshooting

**`RuntimeError: NodeIdentity not set, please pass key and password or call 'hivemind-client set-identity'`.** The bridge has no access key or no password. Do step 4, or give the two options. Use the `--app gsm-bridge` form of step 4, not the short command in the message.

**`RuntimeError: host not set, please pass host and port or call 'hivemind-client set-identity'`.** The bridge has no server address. Give `--host`, or store it in step 4.

**`ConnectionRefusedError: HiveMind refused this identity: invalid api key`.** The server does not know the access key. Compare it with the output of `add-client`.

**`ConnectionRefusedError: the password is wrong: the server rejected the Noise PSK derived from it`.** Compare the password with the output of `add-client`.

**`RuntimeError: timed out waiting for handshake`.** The handshake did not complete. Make sure that hivemind-core runs. Examine `--host`, `--hivemind-port` and the password. The bridge tries 10 more times and stops.

**The server key changed.** The bridge stores the key of hivemind-core at the first connection. A server that was installed again has a different key, and the bridge refuses it:

```text
ConnectionRefusedError: HiveMind refused this identity: the server Noise static key for <host>:<port> does not match the pinned key. Another machine may be answering at this address. Run 'hivemind-client --app gsm-bridge forget-server' only if the master was reinstalled or replaced
```

If you installed the server again, remove the stored key. Give `--host` and `--port` if the identity file does not hold the values that the bridge uses:

```bash
hivemind-client --app gsm-bridge forget-server --host <server-address> --port 5678
```

If you did not change the server, find out which machine answers at that address.

**The key of the bridge changed.** hivemind-core keeps the first key of a client and refuses a different one. This occurs after you delete `~/.config/hivemind/gsm-bridge/` or move the bridge to another machine. Run `hivemind-core reset-noise-pin <node-id>` on the server.

**No reply to any SMS.** Make sure that you ran `allow-msg recognizer_loop:utterance` for this node ID. Without it, hivemind-core answers `hive.policy.denied`, and the bridge sends nothing to the phone. Make sure that hivemind-core has an agent behind it.

**No reply to one SMS.** If no skill speaks a reply, the sender gets nothing ([issue 12](https://github.com/JarbasHiveMind/hivemind-gsm-bridge/issues/12)).

**`failed to send SMS to <number>`.** The modem raised an error. The log shows the cause below this line. The bridge does not try again.

---

[Home](index.md) · [Next →](reference.md)
