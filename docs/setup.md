# Setup

<!-- agent-hint
covers: registration, identity, platform side, Docker, troubleshooting
source: hivemind_gsm_bridge/__init__.py, hivemind_gsm_bridge/__main__.py, Dockerfile, docker-compose.yml
generated: none
verify: ! grep -oE -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" docs/setup.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_gsm_bridge/__main__.py | tr -d "\"") | grep .
see: reference.md, index.md
-->

This page takes you from nothing to a reply on your phone number.

## Start

```bash
git clone https://github.com/JarbasHiveMind/hivemind-gsm-bridge
cd hivemind-gsm-bridge
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow .
hivemind-gsm-bridge \
  --port /dev/ttyUSB2 \
  --host ws://127.0.0.1 \
  --hivemind-port 5678
```

The command needs the identity file of step 2.

## Find the serial device

Put the SIM card in the modem and connect the modem. Then list the devices:

```bash
dmesg | tail -20
ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
```

Many modems make more than one serial device. The AT command port answers `OK` when you type `AT`:

```bash
minicom -D /dev/ttyUSB2 -b 115200
```

Give this device to `--port`. Some USB sticks start as a storage device and need `usb_modeswitch` before the serial devices appear.

`--port` is the serial device. The network port of hivemind-core is `--hivemind-port`. Use `--baud` to change the serial speed (default 115200) and `--sim-pin` for a SIM card with a PIN. Your user needs permission to open the device.

## 1. Register the bridge on hivemind-core

On the machine of hivemind-core:

```bash
hivemind-core add-client --name gsm
hivemind-core allow-msg recognizer_loop:utterance <node-id>
```

`add-client` prints `Node ID`, `Access Key` and `Password`. A new client has no allowed message type:

```text
Allowed Message Types: (none — the client is DENIED on every message)
```

The bridge sends one type, `recognizer_loop:utterance`. `allow-msg` answers:

```text
Allowed 'recognizer_loop:utterance' for gsm
```

The replies need no `allow-msg`.

## 2. Store the identity

On the machine of the bridge:

```bash
hivemind-client --shared set-identity --key <access-key> --password <password> --host ws://127.0.0.1
```

The command ends with `identity saved: .../.config/hivemind/_identity.json`.

The `--shared` option is necessary. The bridge reads only `~/.config/hivemind/_identity.json`, not an identity of an application made with `--app` ([issue 11](https://github.com/JarbasHiveMind/hivemind-gsm-bridge/issues/11)). Without that file it stops, also when you give the credentials as options:

```text
ValueError: refusing to pin a server key in the shared .../.config/hivemind/_identity.json: HIVEMIND-CRYPTO-1 §2 forbids an identity location shared by every application of this user. ...
```

Each program that reads this file uses the same node keys. To run two bridges on one machine, give each one its own `XDG_CONFIG_HOME`, for `set-identity` and for the bridge. `--site-id` does not separate identities.

## 3. Run the bridge

```bash
hivemind-gsm-bridge \
  --port /dev/ttyUSB2 \
  --host ws://127.0.0.1 \
  --hivemind-port 5678
```

`--access-key`, `--password` and `--host` replace the stored values. `--hivemind-port` defaults to 5678 and replaces the stored port also when you do not give it. Then send an SMS. The reply of the assistant arrives on the same phone number.

## Errors at start

The bridge connects to hivemind-core first and opens the modem after that. A wrong `--port` gives this:

```text
== connected to HiveMind
serial.serialutil.SerialException: [Errno 2] could not open port /dev/ttyUSB-none: [Errno 2] No such file or directory: '/dev/ttyUSB-none'
```

## Run with Docker

The image has no identity file, so the container needs a volume with one. Build the image, write the identity to a volume, then start the bridge with the same volume:

```bash
docker build -t hivemind-gsm-bridge .
docker run --rm -v hivemind-gsm-bridge:/root/.config/hivemind --entrypoint hivemind-client hivemind-gsm-bridge --shared set-identity --key <access-key> --password <password> --host ws://hivemind-core
docker run --rm --device=/dev/ttyUSB2 -v hivemind-gsm-bridge:/root/.config/hivemind \
  -e GSM_PORT=/dev/ttyUSB2 \
  -e HIVEMIND_HOST=ws://hivemind-core \
  hivemind-gsm-bridge
```

Set `HIVEMIND_HOST`, because the image default is `ws://127.0.0.1`. The image also reads these variables: `HIVEMIND_ACCESS_KEY`, `HIVEMIND_PASSWORD`, `HIVEMIND_PORT` (5678), `HIVEMIND_SITE_ID`, `HIVEMIND_LANG`, `GSM_BAUD`, `SIM_PIN`, `EXTRA_ARGS` (more options).

`docker-compose.yml` sets the same variables and has no volume. Add the volume to the service before you use it:

```yaml
    volumes:
      - hivemind-gsm-bridge:/root/.config/hivemind
```

Declare `hivemind-gsm-bridge` under the top-level `volumes:` key, with `name: hivemind-gsm-bridge`, so that Compose uses the volume from the commands above.

## Troubleshooting

**No reply to any SMS.** Make sure that `allow-msg recognizer_loop:utterance` was run for this node ID. Without it, hivemind-core answers `hive.policy.denied`, and the bridge sends nothing to the phone number.

**No reply to one SMS.** When no skill answers, the sender gets nothing ([issue 12](https://github.com/JarbasHiveMind/hivemind-gsm-bridge/issues/12)).

**`RuntimeError: timed out waiting for handshake`.** The server does not answer, or the password is wrong. The bridge tries the handshake 10 more times and stops.

**The server key changed.** The bridge stores the key of hivemind-core at the first connection. A server that was installed again has a different key, and the bridge refuses it:

```text
ConnectionRefusedError: HiveMind refused this identity: the server Noise static key for 127.0.0.1:18472 does not match the pinned key. Run 'hivemind-client forget-server' if the master was reinstalled or replaced
```

If you installed the server again, remove the stored key. Give `--host` and `--port` to this command if they differ from the values in the identity file:

```bash
hivemind-client forget-server
```

```text
forgot pinned key for 127.0.0.1:18472
the next connection will trust and pin the key it sees
```

If you did not change the server, find out which machine answers at that address.

**The identity file of the bridge was deleted.** hivemind-core keeps the old key of the client. Run `hivemind-core reset-noise-pin <node-id>` on the server.

---

[Home](index.md) · [Next →](reference.md)
