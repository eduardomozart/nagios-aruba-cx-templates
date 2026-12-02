# Nagios Aruba CX Monitoring

A modular monitoring framework for Aruba AOS-CX switches using SNMP and Nagios Core.

This project provides reusable Nagios commands, templates, hostgroups, and centralized service definitions for monitoring Aruba CX switches without duplicating SNMP OIDs or service blocks across ports and switches.

![Nagios Aruba CX Monitoring](screenshots/img1.png?raw=true)

---

## Features

### Switch Monitoring

- ICMP Reachability
- System Uptime
- Air Intake Temperature
- Internal ASIC Temperature
- Remote ASIC Temperature
- CPU Temperature

> **Note:** Aruba AOS-CX temperature sensors report values in millidegrees Celsius (`mC`) — for example, `45000` equals `45.0 °C`. Thresholds in `services/aruba-cx-system-services.cfg` are configured in `mC` accordingly.

### Interface Monitoring

- Operational Status
- Administrative Status
- Link Speed
- Duplex Mode
- Input Errors
- Output Errors
- Input Discards
- Output Discards
- HC In Octets
- HC Out Octets
- Inbound Unicast
- Outbound Unicast
- Inbound Multicast
- Outbound Multicast
- Inbound Broadcast
- Outbound Broadcast
- Interface Name
- Interface Description (Alias)

### PoE Monitoring

- PoE Administrative State
- Power Pairs
- PoE Detection Status
- PoE Power Class
- PoE Priority
- PoE Label
- Invalid Signature Counter
- Overload Counter
- Short Circuit Counter
- Power Denied Counter
- Generic PoE Error Counter

---

## Supported Platforms

### Network Devices

Tested with:

- Aruba CX 6300 Series

Expected to work with any Aruba AOS-CX platform exposing:

- IF-MIB
- POWER-ETHERNET-MIB
- Aruba Enterprise MIBs

---

## Requirements

### Monitoring Server

- Nagios Core 4.x
- Nagios Plugins
- Net-SNMP
- SNMP v2c or SNMP v3

### Recommended Packages

#### Debian / Ubuntu

```bash
apt install nagios4 nagios-plugins snmp
```

#### Rocky Linux / AlmaLinux / RHEL

```bash
dnf install nagios nagios-plugins-all net-snmp
```

---

## Project Structure

```text
nagios-aruba-cx-templates/
├── commands/
│   └── aruba-cx-commands.cfg
├── templates/
│   ├── aruba-cx-hostgroups.cfg
│   ├── aruba-cx-host-templates.cfg
│   ├── aruba-cx-snmp-templates.cfg
│   ├── aruba-cx-system-template.cfg
│   ├── aruba-cx-port-template.cfg
│   └── aruba-cx-poe-template.cfg
├── services/
│   ├── aruba-cx-system-services.cfg
│   ├── aruba-cx-port-services.cfg
│   └── aruba-cx-poe-services.cfg
├── hosts/
│   ├── SWLOCAL01-1.cfg
│   └── SWLOCAL01-2.cfg
├── LICENSE
└── README.md
```

---

## Nagios Integration (`nagios.cfg`)

Point Nagios Core to the four configuration directories in `/etc/nagios/nagios.cfg`:

```cfg
cfg_dir=/etc/nagios/aruba-cx/commands
cfg_dir=/etc/nagios/aruba-cx/templates
cfg_dir=/etc/nagios/aruba-cx/services
cfg_dir=/etc/nagios/aruba-cx/hosts
```

Make sure `generic-switch` and `generic-service` are already loaded from your standard Nagios templates.

---

## Design Principles

Nagios Core does not support service loops or dynamic `service_description` macro expansion, and `servicegroup` definitions only group existing services visually. To achieve zero-duplication maintenance natively in Nagios Core, this repository uses **Logical Hosts per Port + `hostgroup_name` Propagation**.

If you have never used Nagios Core before, the architecture works in four steps:

1. **Step 1 — Four modular configuration directories (`cfg_dir`)**

   At startup, `/etc/nagios/nagios.cfg` loads every `.cfg` file from `commands/`, `templates/`, `services/`, and `hosts/`. Order on disk does not matter — Nagios reads everything first, links names together, and then validates the full configuration.

   ```mermaid
   flowchart LR
       CFG["nagios.cfg (4 cfg_dir entries)"]
       C["commands/ (how to run checks)"]
       T["templates/ (shared defaults & hostgroups)"]
       S["services/ (what to monitor & intervals)"]
       H["hosts/ (your switches & ports)"]
       CFG --> C
       CFG --> T
       CFG --> S
       CFG --> H
   ```

2. **Step 2 — Composable SNMP & host templates (`use`, `register 0`, and `parents`)**

   Any block with `register 0` is a **blueprint (template)** — Nagios does not monitor it directly, it only copies its settings into hosts that reference it with `use`.
   - **Composable SNMP profiles** in `templates/aruba-cx-snmp-templates.cfg` define `_SNMP_ARGS` for SNMPv2c (`aruba-cx-snmp-v2c`) and SNMPv3 (`aruba-cx-snmp-v3-noauthnopriv`, `aruba-cx-snmp-v3-authnopriv`, `aruba-cx-snmp-v3-authpriv`).
   - **Per-member switch templates** in `hosts/*.cfg` (such as `tpl-SWLOCAL01-1` in `hosts/SWLOCAL01-1.cfg`) select which SNMP profile that switch uses (`aruba-cx-snmp-v2c` active by default; `# use aruba-cx-snmp-v3-authpriv` ready to uncomment per switch) and supply the member's management IP (`address`) and `_VSF_MEMBER`.
   - **Physical switch + logical port hosts**: each physical VSF member (`SWLOCAL01-1`) and each monitored port (`SWLOCAL01-1_1-1-3`) inherits from `tpl-SWLOCAL01-1` plus a default host template in `templates/aruba-cx-host-templates.cfg`. Logical ports set `parents SWLOCAL01-1` so Nagios suppresses port alerts if the switch itself goes down.

   > **Inheritance Order:** In Nagios Core, `use templateA, templateB` gives precedence to the first template (`templateA`). Always list the per-member template first (e.g., `use tpl-SWLOCAL01-1, aruba-cx-port-host-template`) so member-specific `_SNMP_ARGS` and `_VSF_MEMBER` values override template defaults.

   ```mermaid
   flowchart LR
       SNMP["aruba-cx-snmp-v2c (_SNMP_ARGS)"]
       TPL["tpl-SWLOCAL01-1 (IP & _VSF_MEMBER 1)"]
       HTPL["aruba-cx-*-host-template (check/retry defaults)"]
       SW["SWLOCAL01-1 (Physical Switch)"]
       PORT["SWLOCAL01-1_1-1-3 (_IFINDEX 3, _POE_IFINDEX 3)"]

       SNMP -->|"use"| TPL
       TPL -->|"use (first)"| SW
       TPL -->|"use (first)"| PORT
       HTPL -->|"use (defaults)"| SW
       HTPL -->|"use (defaults)"| PORT
       PORT -->|"parents"| SW
   ```

3. **Step 3 — Services defined once and propagated via `hostgroup_name`**

   Every switch, temperature, interface, and PoE service in `services/` is defined **a single time** and bound to a `hostgroup_name` (`aruba-cx-switches`, `aruba-cx-temp-sensors`, `aruba-cx-ports`, `aruba-cx-poe-ports`). Joining those hostgroups automatically attaches every service in the group:
   - `SWLOCAL01-1` joins `aruba-cx-switches` + `aruba-cx-temp-sensors` → receives `PING`, `Uptime`, and 4 temperature checks.
   - `SWLOCAL01-1_1-1-3` joins `aruba-cx-ports` + `aruba-cx-poe-ports` → receives 18 interface checks + 11 PoE checks.

   Any change to an OID, threshold, interval, or new check in `services/` propagates automatically to every matching switch and port on Nagios reload.

   ```mermaid
   flowchart LR
       SW["SWLOCAL01-1"] --> HG1["aruba-cx-switches & aruba-cx-temp-sensors"]
       P3["SWLOCAL01-1_1-1-3"] --> HG2["aruba-cx-ports & aruba-cx-poe-ports"]

       HG1 --> SSVC["aruba-cx-system-services.cfg (6 services)"]
       HG2 --> PSVC["aruba-cx-port-services.cfg (18 services)"]
       HG2 --> POESVC["aruba-cx-poe-services.cfg (11 services)"]

       STPL["aruba-cx-*-template.cfg (intervals & retries)"] -->|"use"| SSVC
       STPL -->|"use"| PSVC
       STPL -->|"use"| POESVC
   ```

4. **Step 4 — Centralized SNMP OIDs & runtime macro expansion (`commands/`)**

   All SNMP OIDs live once in `commands/aruba-cx-commands.cfg`. When a check runs, Nagios replaces every `$...$` placeholder with the host's resolved variables (`$HOSTADDRESS$`, `$_HOSTSNMP_ARGS$`, `$_HOSTVSF_MEMBER$`, `$_HOSTIFINDEX$`, `$_HOSTPOE_IFINDEX$`). For example, checking `PoE Detection Status` on `SWLOCAL01-2_2-1-12`:

   ```mermaid
   flowchart LR
       SVC["Service: PoE Detection Status"] -->|"check_command"| CMD["check_aruba_poe_detection"]
       HOST["Host: SWLOCAL01-2_2-1-12 (IP 192.168.0.145, _VSF_MEMBER 2, _POE_IFINDEX 12)"] -->|"fills $_HOST...$ macros"| CMD
       CMD -->|"runs check_snmp -H 192.168.0.145 -P 2c -C public -o ...105.1.1.1.5.2.12 -c 2:3"| SW["Aruba CX Switch"]
   ```

---

## Current Thresholds

### System & Connectivity (`aruba-cx-switches`)

| Service | Command | Warning | Critical | Check Interval | Retries |
|---|---|---|---|---|---|
| `PING` | `check_aruba_icmp` | `100.0 ms` RTA or `20%` loss (`-w 100.0,20%`) | `500.0 ms` RTA or `60%` loss (`-c 500.0,60%`) | `1 min` | `15` (every `1 min`) |
| `Uptime` | `check_aruba_uptime` | None (informational, `-t 20`) | None (informational, `-t 20`) | `5 min` | `5` (every `2 min`) |

### Temperature Sensors (`aruba-cx-temp-sensors` — Aruba CX 6300)

All temperature thresholds are configured in **millidegrees Celsius (`mC`)**:

| Service | Sensor Sub-Index | Warning | Critical | Check Interval |
|---|---|---|---|---|
| `Temperature - Air Intake` | `4.2.8` | `45000 mC` (`45 °C`) | `50000 mC` (`50 °C`) | `1 min` |
| `Temperature - Internal ASIC` | `3.2.13` | `75000 mC` (`75 °C`) | `85000 mC` (`85 °C`) | `1 min` |
| `Temperature - Remote ASIC` | `4.2.10` | `70000 mC` (`70 °C`) | `80000 mC` (`80 °C`) | `1 min` |
| `Temperature - CPU` | `4.2.1` | `75000 mC` (`75 °C`) | `85000 mC` (`85 °C`) | `1 min` |

> **Why `aruba-cx-temp-sensors` references the Aruba CX 6300:** The `ARUBAWIRED-TEMPSENSOR-MIB` OID tree works across AOS-CX platforms, but the numeric sensor sub-indexes (`4.2.8`, `3.2.13`, `4.2.10`, `4.2.1`) depend on the physical chassis/hardware sensor layout and were tested on the CX 6300. Isolating them in `aruba-cx-temp-sensors` lets other CX models (such as 6200, 6400, 8325, or 8360) omit this hostgroup or use a model-specific one after discovering their sensor sub-indexes via `arubaWiredTempSensorName`:
>
> ```bash
> snmpwalk -v2c -c public 192.168.0.145 1.3.6.1.4.1.47196.4.1.1.3.11.3.1.1.5
> ```

### Interface Checks (`aruba-cx-ports`)

| Service(s) | Command(s) | Expected / Threshold | Check Interval |
|---|---|---|---|
| `Operational Status` | `check_aruba_if_oper` | Expected `1` (`up`, `-r 1`) | `5 min` |
| `Administrative Status` | `check_aruba_if_admin` | Expected `1` (`up`, `-r 1`) | `5 min` |
| `Duplex Mode` | `check_aruba_if_duplex` | Expected `3` (`fullDuplex`, `-r 3`) | `30 min` |
| `Link Speed` | `check_aruba_if_speed` | Informational (`Mbps`) | `30 min` |
| `In Errors`, `Out Errors`, `In Discards`, `Out Discards` | `check_aruba_if_in_errors`, `check_aruba_if_out_errors`, `check_aruba_if_in_discards`, `check_aruba_if_out_discards` | Informational (no threshold) | `5 min` |
| `HC In Octets`, `HC Out Octets` | `check_aruba_if_hcin_octets`, `check_aruba_if_hcout_octets` | Informational (no threshold) | `5 min` |
| `In Unicast`, `Out Unicast`, `In Multicast`, `Out Multicast`, `In Broadcast`, `Out Broadcast` | `check_aruba_if_*_unicast`, `check_aruba_if_*_multicast`, `check_aruba_if_*_broadcast` | Informational (no threshold) | `5 min` |
| `Interface Name`, `Interface Alias` | `check_aruba_if_name`, `check_aruba_if_alias` | Informational | `60 min` |

### PoE Checks (`aruba-cx-poe-ports`)

| Service(s) | Command(s) | Expected / Threshold | Check Interval |
|---|---|---|---|
| `PoE Administrative State` | `check_aruba_poe_admin` | Expected `1` (`true`, `-r 1`) | `30 min` |
| `PoE Detection Status` | `check_aruba_poe_detection` | Expected range `2:3` (`2` = searching, `3` = deliveringPower; `-c 2:3`); Critical on `1` (disabled) or `4`–`6` (fault/test) | `30 min` |
| `PoE Invalid Signature`, `PoE Overload`, `PoE Short Circuit`, `PoE Power Denied`, `PoE Errors` | `check_aruba_poe_invalid_sig`, `check_aruba_poe_overload`, `check_aruba_poe_short`, `check_aruba_poe_denied`, `check_aruba_poe_errors` | Critical if `> 0` (`-c 0`) | `30 min` |
| `PoE Power Pairs`, `PoE Power Class`, `PoE Priority` | `check_aruba_poe_pairs`, `check_aruba_poe_class`, `check_aruba_poe_priority` | Informational (no threshold) | `30 min` |
| `PoE Label` | `check_aruba_poe_label` | Informational (no threshold) | `60 min` |

### Default Retry & Notification Policy

All three service templates (`aruba-system-template`, `aruba-port-template`, and `aruba-poe-template`) share the following defaults unless overridden on a specific service (such as `Uptime` above):

- `max_check_attempts`: `15`
- `retry_interval`: `1` minute
- `notification_interval`: `0` (notify once per state transition)
- `notification_options`: `c` (critical notifications)

---

## SNMPv2c and SNMPv3 Configuration

All SNMP authentication profiles are defined once in [templates/aruba-cx-snmp-templates.cfg](templates/aruba-cx-snmp-templates.cfg):

| Template Name | Protocol & Level | Default `_SNMP_ARGS` |
|---|---|---|
| `aruba-cx-snmp-v2c` | SNMPv2c | `-P 2c -C 'public'` |
| `aruba-cx-snmp-v3-noauthnopriv` | SNMPv3 (`noAuthNoPriv`) | `-P 3 -L noAuthNoPriv -U 'nagios_ro'` |
| `aruba-cx-snmp-v3-authnopriv` | SNMPv3 (`authNoPriv`, `SHA`) | `-P 3 -L authNoPriv -U 'nagios_ro' -a SHA -A 'ChangeMeAuthPass'` |
| `aruba-cx-snmp-v3-authpriv` | SNMPv3 (`authPriv`, `SHA` + `AES`) | `-P 3 -L authPriv -U 'nagios_ro' -a SHA -A 'ChangeMeAuthPass' -x AES -X 'ChangeMePrivPass'` |

### Switching a Host from SNMPv2c to SNMPv3

By default, `hosts/SWLOCAL01-1.cfg` and `hosts/SWLOCAL01-2.cfg` use `aruba-cx-snmp-v2c`. To switch a member to SNMPv3:

1. Edit the credentials in [templates/aruba-cx-snmp-templates.cfg](templates/aruba-cx-snmp-templates.cfg) (for example, update `aruba-cx-snmp-v3-authpriv` with your switch's SNMPv3 username, auth passphrase, and privacy passphrase).
2. In `hosts/<SWITCH>-<MEMBER>.cfg`, comment `use aruba-cx-snmp-v2c` and uncomment `# use aruba-cx-snmp-v3-authpriv`:

   ```nagios
   define host {
       name                    tpl-SWLOCAL01-1
       # Select SNMP profile (edit credentials in templates/aruba-cx-snmp-templates.cfg)
       # use                   aruba-cx-snmp-v2c
       use                     aruba-cx-snmp-v3-authpriv
       address                 192.168.0.145
       _VSF_MEMBER             1
       register                0
   }
   ```

3. *(Optional)* If a specific switch needs different credentials from the shared template, override `_SNMP_ARGS` directly inside that switch's `tpl-<SWITCH>-<MEMBER>` block.

### Testing with `snmpwalk` (SNMPv2c vs. SNMPv3)

Note that Net-SNMP `snmpwalk` uses lowercase flags (`-l`, `-u`), whereas Nagios `check_snmp` uses uppercase flags (`-L`, `-U`):

```bash
# SNMPv2c
snmpwalk -v2c -c public 192.168.0.145 1.3.6.1.2.1.1.3.0

# SNMPv3 (authPriv: SHA + AES)
snmpwalk -v3 -l authPriv -u nagios_ro -a SHA -A 'ChangeMeAuthPass' -x AES -X 'ChangeMePrivPass' 192.168.0.145 1.3.6.1.2.1.1.3.0
```

### Security Notes

- **Avoid `;` in communities or passphrases:** Nagios Core treats `;` as the start of an inline comment.
- **Restrict file permissions:** Set `chmod 640` (owned by `nagios:nagios` or `root:nagios`) on your Nagios config directory and `objects.cache`.
- **Use a dedicated read-only SNMPv3 user** on the Aruba CX switches.
- **Strict CGI hiding (`resource.cfg`):** Because Nagios writes host custom variables (`_SNMP_ARGS`) into `objects.cache`, authenticated Nagios UI users may be able to view them via CGIs. If you need credentials completely hidden from `objects.cache`, define `$USER10$=-P 3 -L authPriv ...` in `/etc/nagios/resource.cfg` and replace `$_HOSTSNMP_ARGS$` with `$USER10$` in `commands/aruba-cx-commands.cfg` (note that `$USERx$` is global rather than per-switch).

---

## Finding Index Values

### Finding `_IFINDEX` (`IF-MIB`)

Before monitoring an interface, determine its stack-wide SNMP `ifIndex`:

```bash
snmpwalk -v2c -c public 192.168.0.145 1.3.6.1.2.1.31.1.1.1.1
```

Example output:

```text
IF-MIB::ifName.1 = STRING: 1/1/1
IF-MIB::ifName.2 = STRING: 1/1/2
IF-MIB::ifName.3 = STRING: 1/1/3
...
IF-MIB::ifName.65 = STRING: 2/1/1
...
IF-MIB::ifName.76 = STRING: 2/1/12
```

In this case, interface `1/1/3` uses `_IFINDEX = 3`, while interface `2/1/12` on VSF member 2 uses `_IFINDEX = 76` (Aruba CX 6300 VSF stacks allocate a stride of 64 per member: `1–52` for member 1, `65–116` for member 2, `129–180` for member 3, `193–244` for member 4 — always verify with `snmpwalk`).

### Finding `_POE_IFINDEX`

For PoE-enabled ports, query `pethPsePortAdminEnable` to find the `<group>.<port>` index:

```bash
snmpwalk -v2c -c public 192.168.0.145 1.3.6.1.2.1.105.1.1.1.3
```

Example output:

```text
POWER-ETHERNET-MIB::pethPsePortAdminEnable.1.3 = INTEGER: true(1)
POWER-ETHERNET-MIB::pethPsePortAdminEnable.2.12 = INTEGER: true(1)
```

Why `_IFINDEX` and `_POE_IFINDEX` are separate variables:

| Variable | MIB Table | Scope in a VSF Stack | Example (`1/1/3` vs `2/1/12`) |
|---|---|---|---|
| `_IFINDEX` | `IF-MIB` (`ifTable` / `ifXTable`) | **Globally unique across the entire stack** | `3` on member 1 (`1/1/3`), `76` on member 2 (`2/1/12`) |
| `_POE_IFINDEX` | `POWER-ETHERNET-MIB` (`pethPsePortTable`) | **Per-member port index** (`<port>` after `<group>.`) | `3` on member 1 (`1.3`), `12` on member 2 (`2.12`) |

Because `commands/aruba-cx-commands.cfg` automatically prepends `$_HOSTVSF_MEMBER$` to PoE OIDs (`1.3.6.1.2.1.105.1.1.1.x.$_HOSTVSF_MEMBER$.$_HOSTPOE_IFINDEX$`), you only set the `<port>` portion in `_POE_IFINDEX` (`_POE_IFINDEX 3` for `1/1/3` → `1.3`, and `_POE_IFINDEX 12` for `2/1/12` → `2.12`).

---

## Adding a New Interface

Add a single logical host block inside `hosts/<SWITCH>-<MEMBER>.cfg`:

```nagios
define host {
    use                     tpl-SWLOCAL01-1, aruba-cx-port-host-template
    host_name               SWLOCAL01-1_1-1-24
    alias                   SWLOCAL01-1 - Port 1/1/24
    parents                 SWLOCAL01-1
    hostgroups              Monitoring-LOCAL01, aruba-cx-ports, aruba-cx-poe-ports
    _IFINDEX                24
    _POE_IFINDEX            24
}
```

- For **non-PoE ports** (such as uplinks), omit `aruba-cx-poe-ports` from `hostgroups` and omit `_POE_IFINDEX`.
- No service definitions or SNMP OIDs need to be copied or edited.

---

## Adding Ports from Another VSF Stack Member

Create a dedicated `hosts/<STACK>-<MEMBER>.cfg` file (such as [hosts/SWLOCAL01-2.cfg](hosts/SWLOCAL01-2.cfg)) with its own `_VSF_MEMBER` template, physical switch host, and logical port hosts reusing the shared stack IP and site hostgroup (`Monitoring-LOCAL01` from [hosts/SWLOCAL01-1.cfg](hosts/SWLOCAL01-1.cfg)):

```nagios
###############################################################################
# SHARED SWITCH TEMPLATE - SWLOCAL01 (VSF MEMBER 2)
# Reuses hostgroup Monitoring-LOCAL01 defined in SWLOCAL01-1.cfg.
###############################################################################

define host {
    name                    tpl-SWLOCAL01-2
    # Select SNMP profile (edit credentials in templates/aruba-cx-snmp-templates.cfg)
    use                     aruba-cx-snmp-v2c
    # use                   aruba-cx-snmp-v3-authpriv
    address                 192.168.0.145
    _VSF_MEMBER             2
    register                0
}

###############################################################################
# PHYSICAL SWITCH - SWLOCAL01-2 (VSF MEMBER 2)
###############################################################################

define host {
    use                     tpl-SWLOCAL01-2, aruba-cx-switch-host-template
    host_name               SWLOCAL01-2
    alias                   Stack SWLOCAL01 - Switch 2
    hostgroups              Monitoring-LOCAL01, aruba-cx-switches, aruba-cx-temp-sensors
}

###############################################################################
# MONITORED PORTS - SWLOCAL01-2 (VSF MEMBER 2)
###############################################################################

# PoE Access Port (2/1/12)
# On Aruba CX 6300 VSF stacks, member 2 interfaces start at ifIndex 65 (2/1/1),
# so port 2/1/12 uses _IFINDEX 76. _POE_IFINDEX 12 combined with _VSF_MEMBER 2
# from tpl-SWLOCAL01-2 resolves to PoE OID suffix 2.12.
define host {
    use                     tpl-SWLOCAL01-2, aruba-cx-port-host-template
    host_name               SWLOCAL01-2_2-1-12
    alias                   SWLOCAL01-2 - Port 2/1/12
    parents                 SWLOCAL01-2
    hostgroups              Monitoring-LOCAL01, aruba-cx-ports, aruba-cx-poe-ports
    _IFINDEX                76
    _POE_IFINDEX            12
}
```

---

## Configuration Validation

Verify the Nagios configuration:

```bash
nagios -v /etc/nagios/nagios.cfg
```

Expected result:

```text
Things look okay - No serious problems were detected.
```

---

## Reloading Nagios

```bash
systemctl reload nagios
```

or

```bash
systemctl restart nagios
```

---

## Contributing

Pull requests are welcome.

If you would like to improve support for Aruba CX platforms, additional sensors, or new monitoring modes, feel free to submit a contribution.

---

## License

Licensed under the [GNU General Public License v2.0](LICENSE) (GPL-2.0).
