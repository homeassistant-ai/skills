# Matter

Home Assistant talks to Matter devices through the Matter server. On HA OS and Supervised installs it runs as the **Matter Server** app (an add-on before 2026.2; slug `core_matter_server`, UI under *Settings → Apps → Matter Server*). On a Container install it is a separate server process. "The server" below means the Matter server either way. Every command below needs an admin user.

## Commissioning

### Choosing the path

**For a new or factory-reset device, offer the Companion app (Android/iOS) first.** The phone does the Bluetooth (BLE) part, so the server needs no Bluetooth and no app restart. In the UI, the **Add Matter device** dialog's "No. It's new." branch hands the job to the phone.

From HA itself, use `matter/commission` with `code`: the QR code text (`MT:...`) or the manual pairing code.

**`matter/commission` defaults to `network_only: true` when the key is left out.** The server then looks for the device only on the IP network. A new or factory-reset Thread or Wi-Fi device is on no network yet and advertises only over BLE, so it is never found.

| Device state | Command | Needs |
|---|---|---|
| New or factory reset, Thread or Wi-Fi: advertising over BLE | `matter/commission` with `code` and `network_only: false` | Working server BLE, plus a Thread dataset (Thread device) or Wi-Fi credentials (Wi-Fi device) |
| Already on the network: Ethernet, or shared from another controller that opened a commissioning window | `matter/commission` with `code` (`network_only` left at `true`) | Nothing extra |

`matter/commission_on_network` takes only the numeric setup PIN, not a pairing code, and pairs whichever device on the network matches it. Use it only when no pairing code is available.

In the UI, **Add manually** on the Matter **Options** page (`/config/matter/options`) sends `network_only: false`. The **Add Matter device** dialog sends `true`, for a device already in use elsewhere.

### Check the server before BLE commissioning

The Matter config entry's diagnostics (`GET /api/diagnostics/config_entry/<entry_id>`) carry the server's state under `data.server.info`. That download also holds every node's attributes. If a Matter device already exists, its device diagnostics (`.../config_entry/<entry_id>/device/<device_id>`) carry the same fields under `data.server_info` and are much smaller.

| Field | Meaning |
|---|---|
| `bluetooth_enabled: false` | No BLE. A BLE-only device cannot be found, and the server sends no network credentials to any device. Fix: [Turning on BLE](#turning-on-ble) |
| `ble_proxy_enabled: true` | The server expects HA to provide BLE. `bluetooth_enabled` is then `true` even when HA never connected the proxy. Also check that the `bluetooth` integration is loaded, with a connectable adapter or ESPHome Bluetooth proxy in range of the device. If `bluetooth` was set up after Matter, reload the Matter integration: HA connects the proxy only at Matter setup, and a failure there only logs a warning |
| `thread_credentials_set: false` | A Thread device gets no Thread network. Fix: [Network credentials](#network-credentials) |
| `wifi_credentials_set: false` | A Wi-Fi device gets no Wi-Fi network. Fix: [Network credentials](#network-credentials) |

The server stores credentials in its data directory and loads them again on start, so a restart does not clear them. A `true` field says only that credentials are stored, not for which network (diagnostics redact the Wi-Fi SSID). If the user has changed networks, or you cannot tell, set them again: each command replaces what is stored.

### Turning on BLE

BLE is off in the Matter Server app by default. Set the app option `ble_proxy: true` (experimental; needs app 9.0.0 or later and HA 2026.6 or later) and restart the app. The server then uses HA's own Bluetooth stack, so the `bluetooth` integration must be loaded. The older `bluetooth_adapter_id` option is deprecated; if both are set, `ble_proxy` is used and `bluetooth_adapter_id` is ignored. Without the app, start the server with `--ble-proxy`.

This changes the app's configuration and restarts it. Every Matter device is unavailable until the server is back and has reconnected to it. Ask the user first.

### Network credentials

**Thread:** use the dataset of the Thread network the device should join: the one the user named, otherwise the preferred one.

1. `thread/list_datasets`: pick the entry for the network the user named, otherwise the one with `preferred: true`, and read its `dataset_id`. If datasets are listed but none is preferred, show them (`network_name`, `extended_pan_id`) and ask the user which network the device should join. If the `thread` integration is not set up, or the list is empty, HA knows no Thread network: stop and tell the user.
2. `thread/get_dataset_tlv` with that `dataset_id`: returns the dataset as a hex `tlv` string.
3. `matter/set_thread` with `thread_operation_dataset` set to that hex string.

**Wi-Fi:** `matter/set_wifi_credentials` with `network_name` and `password`. Only the user knows the password, so ask for it.

### After a timeout

The server keeps commissioning after the caller stops waiting. A client-side timeout does not mean the attempt failed.

A re-added device often keeps its old device entry: HA merges it by serial number when the device reports a usable one. Without one it gets a new entry. Either way it gets a new `deviceid_` identifier. So before sending the code, note the `deviceid_...` identifiers of the Matter devices in the device registry. After a timeout, look for a new `deviceid_` identifier on a device whose manufacturer and model match the one being added. If one appeared, commissioning worked. Only when none appeared, and the device is still in pairing mode, retry.
