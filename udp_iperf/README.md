# UDP/TCP Iperf Demo

Throughput measurement application for Morse Micro HaLow (802.11ah) devices using the iperf protocol. Supports all four iperf roles: UDP server, UDP client, TCP server, and TCP client. The mode is selected at runtime via the config store — no recompile needed.

## Quick Start

1. Edit [config.hjson](config.hjson) with your network credentials and the desired iperf mode.
2. Flash and program the config store (see below).
3. Build and flash the firmware via PlatformIO.
4. Run the matching iperf command on the AP/host (printed in the serial output after connect).
5. Open the serial monitor at 115200 baud to watch results.

## Building, Uploading, and Monitoring

The default build target is `mm-mm8108-ekh05`. Supported environments:

| PlatformIO environment | Board |
|---|---|
| `mm-mm8108-ekh05` | MM-EKH05 (SPI) |
| `mm-mm8108-ekh05-sdio` | MM-EKH05 (SDIO) |
| `mm-ekh18-wb55` | MM-EKH18 WB55 |

All of the following can be done from the **PlatformIO UI** in VS Code (the alien-head sidebar icon) without using the terminal:

- **Switch environment**: Open the PlatformIO sidebar → expand the project → select a different environment under "Project Tasks". The active environment is also shown in the VS Code status bar at the bottom; click it to switch.
- **Build**: Click the checkmark (✓) button in the status bar, or PlatformIO sidebar → *\<environment\>* → **Build**.
- **Upload (flash firmware)**: Click the right-arrow (→) button in the status bar, or PlatformIO sidebar → **Upload**. Compiles if needed and flashes the device over the debug probe.
- **Serial monitor**: Click the plug icon in the status bar, or PlatformIO sidebar → **Monitor**. Baud rate is set to 115200 in `platformio.ini`. If you have multiple serial ports connected, uncomment `monitor_port` in [platformio.ini](platformio.ini) and set it to the correct port.
- **Upload + Monitor in one step**: PlatformIO sidebar → **Upload and Monitor**.

## Programming the Config Store

The config store must be programmed separately from the firmware. The easiest way is via PlatformIO custom targets (the MM-IoT-SDK platform provides these):

```bash
# Erase existing config, then write the new one
pio run -e mm-mm8108-ekh05 -t erase_configstore
pio run -e mm-mm8108-ekh05 -t program_configstore
```

These also appear in the PlatformIO sidebar under the active environment → **Custom** → **Erase Config Store** / **Program Config Store**.

Alternatively, you can program the config store manually using the SDK tools. From the `mm-iot-sdk-mm8108/framework` directory:

```sh
# First time only: sync the Python environment
pipenv sync

# Start OpenOCD (in a separate terminal)
openocd -f src/platforms/mm-ekh08-u575/openocd.cfg

# Write config to device
pipenv run ./tools/platform/program-configstore.py \
    -H localhost -p mm-ekh08-u575 \
    write-json path/to/udp_iperf/config.hjson
```

Replace `mm-ekh08-u575` with your actual platform name.

## Modes of Operation

Set `iperf.mode` in `config.hjson` to one of:

| Value | Role | Description |
|---|---|---|
| `udp_server` | RX | Device listens for incoming UDP streams from a host iperf client |
| `tcp_server` | RX | Device listens for incoming TCP connections from a host iperf client |
| `udp_client` | TX | Device sends a UDP stream to a host iperf server |
| `tcp_client` | TX | Device connects and sends a TCP stream to a host iperf server |

After connecting, the device prints the exact iperf command to run on the host. For example, in `udp_server` mode it prints:

```
Execute cmd on AP 'iperf -c 192.168.12.100 -p 5001 -i 1 -u -b 20M' for IPv4
```

Run that on the host to start the test.

## Configuration Reference

All settings are loaded at runtime from the config store. Reprogram the config store and reboot to apply changes — no recompile needed.

### Wi-Fi Settings

| Key | Type | Default | Description |
|---|---|---|---|
| `wlan.ssid` | string | `MorseMicro_HaLow` | SSID of the HaLow AP |
| `wlan.password` | string | `12345678` | Passphrase (unused if security is `open`) |
| `wlan.security` | string | `sae` | Security mode: `sae`, `owe`, or `open` |
| `wlan.country_code` | string | `US` | Two-letter regulatory domain code |
| `wlan.power_save_mode` | string | `enabled` | `enabled` or `disabled`. For throughput testing, `disabled` generally gives higher, more consistent results. |
| `wlan.sgi_enabled` | bool | `true` | Short Guard Interval. Enabled by default to increase throughput. |
| `wlan.ampdu_enabled` | bool | `true` | A-MPDU aggregation. Enabled by default to increase throughput. |
| `wlan.macaddr` | string | — | Override MAC address |
| `wlan.bssid` | string | — | Lock to a specific AP BSSID |
| `wlan.station_type` | string | — | `sensor` or `non_sensor` |
| `wlan.mcs10_mode` | string | — | MCS10 behavior: `disabled`, `forced`, or `auto` |

### IP Settings

| Key | Type | Default | Description |
|---|---|---|---|
| `ip.dhcp_enabled` | bool | `true` | Use DHCP. Set to `false` for static IP. |
| `ip.ip_addr` | string | — | Static IPv4 address (DHCP disabled only) |
| `ip.netmask` | string | — | Subnet mask (DHCP disabled only) |
| `ip.gateway` | string | — | Default gateway (DHCP disabled only) |
| `ip6.autoconfig` | bool | `true` | Enable IPv6 SLAAC |
| `ip6.ip_addr` | string | — | Static IPv6 address (autoconfig disabled only) |

### Iperf Settings

| Key | Type | Default | Description |
|---|---|---|---|
| `iperf.mode` | string | `udp_server` | Mode of operation: `udp_server`, `tcp_server`, `udp_client`, or `tcp_client` |
| `iperf.server` | string | Gateway IP | IP address of the iperf server to connect to (client modes only). Defaults to the DHCP gateway if not set. |
| `iperf.port` | uint | `5001` | Port used in both server (listen) and client (connect) modes |
| `iperf.amount` | int | `-10` | Transfer duration or size. **Negative** = number of seconds (e.g. `-60` → run for 60 s). **Positive** = bytes to transfer (e.g. `1000000` → send 1 MB). Client modes only. |

#### UDP Client Only

| Key | Type | Default | Description |
|---|---|---|---|
| `iperf.bandwidth_kbps` | uint | `0` | Offered load in kbps. `0` means unlimited (send as fast as possible). Set this to a specific value (e.g. `2000` for 2 Mbps) to simulate a constrained source and avoid overwhelming the link. |
| `iperf.packet_size` | uint | `0` | UDP datagram payload size in bytes. `0` uses the iperf default (~1460/1440 bytes). Reduce this (e.g. `200`) to simulate small-packet IoT traffic or to stress packet-rate handling. |
| `iperf.warmup_amount` | int | `0` | Optional warmup run before measurement. Set to a negative number of seconds (e.g. `-3` for a 3 s warmup). Warmup traffic is sent using the same settings as the real run; results are printed with a `[WARMUP]` prefix and not counted. Set to `0` to skip. |

### TWT (Target Wake Time) Settings

TWT is a power-saving feature of 802.11ah that lets the device negotiate scheduled wake windows with the AP. It is most relevant to client modes where the device controls when it transmits.

| Key | Type | Default | Description |
|---|---|---|---|
| `twt.enabled` | bool | `false` | Enable TWT negotiation before connecting |
| `twt.wake_interval_us` | uint | `200000` | Requested interval between wake windows, in microseconds (e.g. `200000` = 200 ms) |
| `twt.min_wake_duration_us` | uint | `120000` | Minimum wake window duration, in microseconds. Must be large enough to complete the desired transfer in each window. |

TWT duty cycle is approximately `min_wake_duration_us / wake_interval_us`. For example, 120 ms wake / 200 ms interval ≈ 60% duty cycle.

### Board Configuration File

| Key | Type | Description |
|---|---|---|
| `bcf_file` | file path | Path to the `.mbin` Board Configuration File for your module. Match the suffix to the part number on your module label (e.g. `bcf_mf15457.mbin` for MM6108-MF15457). |

## Changing Things Between Runs

No recompile is needed for any of the above settings. Update `config.hjson` and reprogram the config store.

**Common things to change per run:**

- **Switch modes**: Change `iperf.mode` between `udp_server`, `udp_client`, `tcp_server`, `tcp_client` to measure RX vs TX, or UDP vs TCP throughput.
- **Test duration**: Change `iperf.amount` to a negative number of seconds. Longer runs (e.g. `-60` or `-120`) give more stable averages; shorter runs (e.g. `-10`) are useful for quick checks.
- **Change the target server**: Change `iperf.server` to the IP of whichever machine is running the iperf server.
- **Limit offered load (UDP client)**: Set `iperf.bandwidth_kbps` to test at a specific data rate (e.g. `500` for 500 kbps, `2000` for 2 Mbps). Leaving it at `0` sends unlimited traffic, which is useful for finding the maximum throughput but may saturate the link.
- **Small-packet IoT simulation**: Set `iperf.packet_size` to a small value like `100`–`300` bytes. This tests packet-rate performance rather than bulk throughput and is more representative of sensor data workloads.
- **Warmup (UDP client)**: Set `iperf.warmup_amount` to e.g. `-3` to do a 3-second warmup before the real measurement. This lets the radio reach thermal and rate-adaptation steady state before results are recorded.
- **Power save effect**: Toggle `wlan.power_save_mode` between `enabled` and `disabled`. Disabling power save usually increases throughput and reduces jitter; enabling it reduces average current.
- **Aggregation effect**: Toggle `wlan.ampdu_enabled` to see how A-MPDU aggregation affects throughput. For large UDP packets it typically provides a significant gain.
- **Short Guard Interval**: Toggle `wlan.sgi_enabled`. SGI increases the raw data rate at the cost of slightly reduced range.
- **TWT throughput test**: Enable `twt.enabled` and adjust `twt.wake_interval_us` / `twt.min_wake_duration_us` to observe throughput vs power-save trade-offs.
- **Different port**: Change `iperf.port` if your host iperf server uses a non-default port, or to avoid conflicts with other services.
- **Static IP**: Set `ip.dhcp_enabled` to `false` and fill in the static address fields to eliminate DHCP from the connection sequence.

## Host-Side Iperf Commands

The device prints the exact command to use after it connects. For reference:

| Device mode | Host command |
|---|---|
| `udp_server` (device RX) | `iperf -c <device-ip> -p 5001 -i 1 -u -b 20M` |
| `tcp_server` (device RX) | `iperf -c <device-ip> -p 5001 -i 1` |
| `udp_client` (device TX) | `iperf -s -u -p 5001 -i 1` |
| `tcp_client` (device TX) | `iperf -s -p 5001 -i 1` |

For IPv6, add `-V` and use the link-local address printed by the device (e.g. `iperf -c FE80::1%wlan0 -p 5001 -i 1 -V`).

Adjust `-b` on the host side when driving the device in server mode to match the expected link capacity.

## Interpreting Output

At the end of each transfer the device prints a report:

```
Iperf Report
  Remote Address: 192.168.12.224:5001
  Local Address:  192.168.12.100:5001
  Transferred: 1 MBytes, duration: 10000 ms, bandwidth: 1024 kbps
```

- **Transferred**: Total bytes moved during the measurement window.
- **Duration**: Actual wall-clock duration of the transfer in milliseconds.
- **Bandwidth**: Average throughput in kbps. This is the primary result. Compare across runs to evaluate the effect of parameter changes.

In server mode the device remains listening and prints a new report each time a client connects. In client mode it exits after one transfer.

Warmup reports are prefixed with `[WARMUP]` and do not reflect the final result.

## Notes

- `wlan.sgi_enabled` and `wlan.ampdu_enabled` are both enabled in the default config because they generally improve throughput. Disable them individually to quantify their contribution.
- The compile-time default mode is `IPERF_UDP_SERVER`. If `iperf.mode` is not present in the config store, the device falls back to UDP server mode.
- The default server port is `5001`, matching iperf v2 conventions. iperf3 defaults to `5201` — set `iperf.port` accordingly if using iperf3 on the host.
