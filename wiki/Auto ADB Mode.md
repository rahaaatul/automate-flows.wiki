# Auto ADB over TCPIP

A flow to automatically activate wireless debugging and set ADB over TCP/IP port 5555, allowing you to continue using your device seamlessly without manual reconfiguration after every restart.

Table of Contents

- [Auto ADB over TCPIP](#auto-adb-over-tcpip)
  - [Getting Started](#getting-started)
    - [Download](#download)
    - [Configuration](#configuration)
      - [Giving Permissions](#giving-permissions)
      - [Pairing Automate](#pairing-automate)
      - [Installing Generated Key](#installing-generated-key)
  - [Troubleshooting](#troubleshooting)
  - [Contribute](#contribute)

## Getting Started

### Download

1. Open Automate and go to community.
2. Find [Auto ADB over TCPIP](https://llamalab.com/automate/community/flows/48004) in community tab.
3. Click on Download and go to flows tab.

### Configuration

#### Giving Permissions

1. Open Automate settings.
2. Find **Privileges** under **Access Control**, tap then give access to:
   - `Access location in the background`
   - `Show Notifications`
   - `Modify System Settings`
   - `Modify Secure System Settings`
   - `Ignore App Hibernation`
   - `Ignore Battery Optimizations`
   - `Schedule Exact Alarms`
3. Check **Run on system startup** under **Safety**.

#### Pairing Automate

1. Find **Privileged service start method** under **Privileged & Superuser**
   1. Select `Android Debug Bridge (ADB)`
   2. Go to **Developer options** and turn on **Wireless debugging**:
      - Check `Always allow on this network`.
      - Select allow on `allow wireless debugging on this network`.
   3. Tap on **Pair Device with pairing code**.
      - Enter `Wi-Fi pairing code` to `Enter code that's shown` dialog at the top.

#### Installing Generated Key

> [!NOTE]
>
> - Skip the next step if you already have a **generated key**.
>

1. Open **Block #6** `ADB protocol set`.
2. Tap on **INSTALL GENERATED KEY**.
3. Choose **VPN & app user certificate** if prompted.
4. Rename it to `Automate`, or whatever you prefer and save it.
5. Select the generated key in **Keychain alias** under Input Arguments and save.
6. Go to **Block #18** `ADB shell command` and repeat step 5.
7. Save and start the flow.

<!-- ## Blocks

### [Broadcast Receive](https://llamalab.com/automate/doc/block/broadcast_receive.html)

|     Action     |
| :------------: |
| Boot Completed |

### [System Setting Set](https://llamalab.com/automate/doc/block/system_setting_set.html)

| Category |        Name        | Value |
| :------: | :----------------: | :---: |
|  Global  | "adb_wifi_enabled" |  `1`  |

### [Network Service Discover](https://llamalab.com/automate/doc/block/nsd_discover.html)

|      Service Type       |
| :---------------------: |
| "_adb-tls-connect._tcp" |

### [ADB Protocol Set](https://llamalab.com/automate/doc/block/adb_protocol_set.html)

| Protocol | TCP/IP Port | Hostname | Port  |
| :------: | :---------: | :------: | :---: |
|  TCP/IP  |    5555     |  hosts   | ports |

> [!Note]
>
> - Hostname and Port are using variable we got from Network Service Discover.

---

## How Does It Work?

1. **Boot Completion Wait:**
    - The flow waits until the device finishes booting using [Broadcast Receive](#broadcast-receive) block.
2. **ADB Restart Notification:**
    - After boot completion, it displays a notification asking if the user wants to restart ADB in TCPIP mode.
3. **Wi-Fi Connection Check:**
    - If the user clicks on the notification, it immediately checks if the device is connected to Wi-Fi.
    - If connected, it proceeds; otherwise, it waits for the device to connect to Wi-Fi.
4. **Enable Wireless Debugging:**
    - It enables wireless debugging using the [System Setting Set](#system-setting-set) block.
5. **Hostname and Port Discovery:**
    - The flow attempts to find the hostname and port for connection using the [Network Service Discover](#network-service-discover) block.
    - If no information is found, it continues trying until it discovers the hostname and port.
6. **Set TCPIP to 5555:**
    - It sets the TCPIP to port 5555 using the [ADB Protocol Set](#adb-protocol-set) block.
    - If this step fails, the flow turns off wireless debugging and starts again from block 4.

> [!Note]
>
> - For first-time use, the flow starts from the **Is Wi-Fi Connected** block to ensure everything is working as expected.

--- -->

## Troubleshooting

> [!NOTE]
>
> - If fixes below don't work for you, [create an issue](https://github.com/rahaaatul/automate-flows/issues) **in detail**.

- `android.security.KeyChainException: Certificate or private key inaccessible: Automate`
  - [Install Generated Key](#installing-generated-key).

- `com.llamalab.automate.RequiredArgumentNullException: alias`
  - [Install Generated Key](#installing-generated-key).

- `android.security.KeyChainException: Certificate or private key inaccessible:{certificate}`
  - [Re-install Generated Key](#installing-generated-key).

- `android.system.ErrnoException: isConnected failed: ECONNREFUSED (Connection refused)`
  - Try **Forget privileged service ADB keys** in Automate Settings under **Privileged & Superuser**, then [pair again](#pairing-automate).

- `javax.net.ssl.SSLProtocolException: Read error: ssl=0xb400007dbbf10988: Failure in SSL library, usually a protocol error`
  - Try [pairing again](#pairing-automate).

- `error:10000416:SSL routines:OPENSSL_internal:SSLV3_ALERT_CERTIFICATE_UNKNOWN (external/boringssl/src/ssl/tls_record.cc:592 0xb400007dbaa83600:0x00000003)`
  - Try [pairing again](#pairing-automate).

## Contribute

If you find any mistakes in the flow or missing information on this documentation or want to support financially, you can do so in the comments by commenting.

Thank you for using the flow.
