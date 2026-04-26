# Ping Demo

ICMP ping demonstration for Morse Micro HaLow (802.11ah) devices. The device connects to a Wi-Fi AP, sends a configurable number of ICMP echo requests to a target host, and prints round-trip time statistics.

## Quick Start

1. Edit [config.hjson](config.hjson) with your network credentials and target IP.
2. Flash and program the config store (see below).
3. Build and flash the firmware via PlatformIO.
4. Open the serial monitor at 115200 baud to watch output.

## Building, Uploading, and Monitoring

The default build target is `mm-mm8108-ekh05`. Supported environments:

| PlatformIO environment | Board |
|---|---|
| `mm-mm8108-ekh05` | MM-EKH05 (SPI) |
| `mm-mm8108-ekh05-sdio` | MM-EKH05 (SDIO) |
| `mm-ekh18-wb55` | MM-EKH18 WB55 |

All of the following can be done from the **PlatformIO UI** in VS Code (the alien-head sidebar icon) without using the terminal:

- **Switch environment**: Open the PlatformIO sidebar → expand the project → select a different environment under "Project Tasks". The active environment is also shown in the VS Code status bar at the bottom; click it to switch.
- **Build**: Click the checkmark (✓) button in the status bar, or go to the PlatformIO sidebar → *\<environment\>* → **Build**.
- **Upload (flash firmware)**: Click the right-arrow (→) button in the status bar, or use PlatformIO sidebar → **Upload**. This compiles if needed and flashes the device over the debug probe.
- **Serial monitor**: Click the plug icon in the status bar, or PlatformIO sidebar → **Monitor**. The baud rate is set to 115200 in `platformio.ini`. If you have multiple serial ports connected, uncomment `monitor_port` in [platformio.ini](platformio.ini) and set it to the correct port to avoid picking the wrong one.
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
    write-json path/to/ping/config.hjson
```

Replace `mm-ekh08-u575` with your actual platform name.

## Configuration Reference

All settings live in [config.hjson](config.hjson) and are loaded at runtime from the device's config store. No recompile needed when changing these — just reprogram the config store and reboot.

### Wi-Fi Settings

| Key | Type | Default | Description |
|---|---|---|---|
| `wlan.ssid` | string | `MorseMicro_HaLow` | SSID of the HaLow AP to connect to |
| `wlan.password` | string | `12345678` | Wi-Fi passphrase (not used if security is `open`) |
| `wlan.security` | string | `sae` | Security mode: `sae`, `owe`, or `open` |
| `wlan.country_code` | string | `US` | Two-letter regulatory domain code (e.g. `US`, `AU`, `JP`) |
| `wlan.power_save_mode` | string | `disabled` | Power save: `enabled` or `disabled`. Disable for lowest latency pings. |
| `wlan.macaddr` | string | — | Override MAC address (e.g. `02:00:12:34:56:78`) |
| `wlan.bssid` | string | — | Lock connection to a specific AP BSSID |
| `wlan.station_type` | string | — | S1G STA type: `sensor` or `non_sensor` |
| `wlan.sgi_enabled` | bool | — | Enable Short Guard Interval for higher throughput |
| `wlan.ampdu_enabled` | bool | — | Enable A-MPDU aggregation |
| `wlan.mcs10_mode` | string | — | MCS10 behavior: `disabled`, `forced`, or `auto` |

### IP Settings

| Key | Type | Default | Description |
|---|---|---|---|
| `ip.dhcp_enabled` | bool | `true` | Use DHCP. Set to `false` to use static IP. |
| `ip.ip_addr` | string | — | Static IPv4 address (only if DHCP disabled) |
| `ip.netmask` | string | — | Subnet mask (only if DHCP disabled) |
| `ip.gateway` | string | — | Default gateway (only if DHCP disabled) |
| `ip6.autoconfig` | bool | `true` | Enable IPv6 SLAAC autoconfiguration |
| `ip6.ip_addr` | string | — | Static IPv6 address (only if autoconfig disabled) |

### Ping Settings

| Key | Type | Default | Description |
|---|---|---|---|
| `ping.target` | string | Gateway IP | IP address to ping. Defaults to the DHCP gateway if not set. |
| `ping.count` | uint | `20` | Number of pings to send. Set to `0` to run indefinitely. |
| `ping.size` | uint | `56` | Payload size in bytes (excluding 8-byte ICMP header). Common values: `56` (standard), `1016` (large). |
| `ping.interval` | uint | `1000` | Interval between successive ping requests, in milliseconds. |
| `ping.warmup_count` | uint | `3` | Number of warmup pings sent and discarded before measurement begins. Lets ARP and routing settle so results reflect steady state. Set to `0` to skip. |
| `ping.post_ping_delay_ms` | uint | `10000` | How long (ms) to stay connected after pings finish before disconnecting. Useful for measuring idle current. |

### Board Configuration File

| Key | Type | Description |
|---|---|---|
| `bcf_file` | file path | Path to the `.mbin` Board Configuration File for your specific module (e.g. `bcf_mf15457.mbin`). Match the suffix to the part number on your module label. |

## Changing Things Between Runs

No recompile is needed for any of the settings above — update `config.hjson` and reprogram the config store.

**Common things to change per run:**

- **Different target**: Change `ping.target` to any reachable IPv4 address on the network.
- **Different packet size**: Change `ping.size`. Use `56` for standard pings, larger values (e.g. `512`, `1016`) to stress the link or measure MTU sensitivity.
- **More or fewer packets**: Change `ping.count`. Set to `0` for a continuous ping that runs until power-cycled.
- **Faster/slower pings**: Change `ping.interval` (milliseconds). Lower values increase load; very low values (< 100 ms) may cause queuing effects.
- **Skip warmup**: Set `ping.warmup_count` to `0` if you want results from the very first packet.
- **Power save testing**: Toggle `wlan.power_save_mode` between `enabled` and `disabled` to see its effect on RTT. Expect higher and more variable latency with power save on.
- **Static vs DHCP**: Set `ip.dhcp_enabled` to `false` and fill in `ip.ip_addr`, `ip.netmask`, `ip.gateway` for a static address, which avoids DHCP delay on startup.
- **Country/regulatory**: Change `wlan.country_code` when testing in different regions.

## Interpreting Output

The device prints one line per received reply plus a summary on completion:

```
Running 3 warmup ping(s) (results discarded)...
Warmup complete. Starting measurement.

Ping 192.168.12.224 1016(1024) bytes of data.
(192.168.12.224) seq=1 time=12 ms | transmitted/received = 1/1, round-trip min/avg/max = 12/12/12 ms
(192.168.12.224) seq=2 time=11 ms | transmitted/received = 2/2, round-trip min/avg/max = 11/11/12 ms
...

--- 192.168.12.224 ping statistics ---
20 packets transmitted, 20 packets received, 0.000% packet loss
round-trip min/avg/max = 11/13/28 ms
```

If no reply arrives within the interval, the transmitted count advances without a received count increment. High `min/avg/max` spread indicates link instability or retransmission.

## Notes

- The application disconnects from Wi-Fi after `ping.post_ping_delay_ms` elapses. This delay exists so that a current probe can capture the idle-connected state after pinging.
- Debug GPIO pins reflect the current state (booting → connecting → connected → pinging → done → idle → terminating) for use with a logic analyzer or oscilloscope.
