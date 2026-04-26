# Wi-Fi HaLow Setup Guide

This guide walks through setting up a Morse Micro Wi-Fi HaLow access point using the web wizard UI, formatted for clean viewing on GitHub.

## What You Need

- EK-H05 (IoT development board), powered by USB (micro-USB cable)
- EK-H19 USB dongle evaluation kit
- Router with EK-H19 inserted
- Ethernet cable (recommended), or direct connection to the router's default network
- A laptop/PC with a web browser

## Default Values Used in This Guide

You can change these, but the screenshots and examples below use:

- Username: `root`
- Initial password at first login page: *(blank)*
- Setup password: `12345678`
- Hostname: `MorseMicro_HaLow`
- HaLow SSID: `MorseMicro_HaLow`
- 2.4 GHz SSID: `MorseMicro`
- 5 GHz SSID: `MorseMicro_5G`

## Step-by-Step Setup

### 1) Connect Hardware and Open the Router UI

1. Connect EK-H05 to your laptop with USB.
2. Insert EK-H19 into the router.
3. Power on the router.
4. Connect your laptop to the router (Ethernet to LAN is recommended).
5. Open a browser and go to `http://192.168.8.1`.
6. Log in as `root` with no password.

![Initial login screen](assets/setup1.png)

### 2) Run Initial Wizard Configuration

1. Keep country as `US - United States` (or your actual region).
2. Set hostname/password values.
3. Click **Apply**.

![Initial setup values](assets/setup2.png)

### 3) Select Standard Wi-Fi HaLow Wizard

Choose **Standard Wi-Fi HaLow**.

![Wizard selection screen](assets/setup3.png)

### 4) Choose Device Mode

Select **Access Point** (as shown in this guide), then click **Next**.

![Access Point mode selection](assets/setup4.png)

### 5) Configure HaLow Access Point

Set or confirm:

- SSID: `MorseMicro_HaLow`
- Passphrase: `12345678`
- Width: choose based on your test goal (`1/2/4/8 MHz`)
- Channel: select a valid channel for your region

Then click **Next**.

![HaLow AP settings](assets/setup5.png)

### 6) Configure Upstream Network

Use the default upstream settings unless your network requires something custom.  
In this example:

- Upstream: `Ethernet (eth0)`
- Traffic mode: `Router with Firewall`

Then click **Next**.

![Upstream network settings](assets/setup6.png)

### 7) Configure 2.4 GHz AP (Optional but Enabled Here)

Enable 2.4 GHz AP if needed and set:

- SSID: `MorseMicro`
- Passphrase: `12345678`
- Encryption: `WPA2-PSK`

Click **Next**.

![2.4 GHz AP settings](assets/setup7.png)

### 8) Configure 5 GHz AP (Optional but Enabled Here)

Enable 5 GHz AP if needed and set:

- SSID: `MorseMicro_5G`
- Passphrase: `12345678`
- Encryption: `WPA2-PSK`

Click **Next**.

![5 GHz AP settings](assets/setup8.png)

### 9) Apply Configuration

Review the final summary, then click **Apply** to save and activate settings.

Important: after applying, the admin IP changes from `192.168.8.1` to `192.168.12.1`.

![Final apply screen and IP change notice](assets/setup9.png)

### 10) Log In Again at New IP

Reconnect if needed, browse to `http://192.168.12.1`, then log in:

- Username: `root`
- Password: `12345678`

![Login after IP change](assets/setup10.png)

### 11) Verify Status Dashboard

Confirm your APs and local network are up on the Home dashboard.

![Status dashboard](assets/setup11.png)

## Notes

- If you only need HaLow, you can leave 2.4 GHz/5 GHz AP disabled.
- Higher HaLow bandwidth can increase throughput but offers fewer channel options.
- If you lose access after applying settings, reconnect to the updated subnet and retry `http://192.168.12.1`.
