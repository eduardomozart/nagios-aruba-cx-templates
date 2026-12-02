# Nagios Aruba CX Monitoring

A modular monitoring framework for Aruba AOS-CX switches using SNMP and Nagios Core.

This project provides reusable Nagios templates, commands, and service definitions for monitoring Aruba CX switches without duplicating SNMP OIDs across configuration files.

The primary goal is to simplify maintenance by centralizing interface monitoring logic while keeping interface-specific values such as ifIndex and PoE indexes easy to manage.

---

## Features

### Switch Monitoring

- ICMP Reachability
- System Uptime
- Air Intake Temperature
- Internal ASIC Temperature
- Remote ASIC Temperature
- CPU Temperature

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
- PoE Detection Status
- PoE Power Class
- PoE Priority
- PoE Label
- Power Pairs
- Invalid Signature Counter
- Power Denied Counter
- Overload Counter
- Short Circuit Counter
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
nagios-aruba-cx-monitoring/

├── commands/
│   └── aruba-cx-commands.cfg
│
├── templates/
│   ├── aruba-cx-port-template.cfg
│   └── aruba-cx-poe-template.cfg
│
├── hosts/
│   └── SWLOCAL01.cfg
│
├── services/
│   ├── SWLOCAL01-system.cfg
│   └── SWLOCAL01-port-1-1-3.cfg
│
└── README.md
```

---

## Design Principles

This repository intentionally separates:

### Monitoring Logic

Stored in:

```text
commands/
templates/
```

SNMP OIDs are defined once and reused everywhere.

### Device Definitions

Stored in:

```text
hosts/
```

Switch-specific information such as:

- Hostname
- IP Address
- Host Groups

### Interface Definitions

Stored in:

```text
services/
```

Only interface-specific parameters are configured.

This approach reduces duplication and allows changes to SNMP OIDs in a single location.

---

## Finding the Correct ifIndex

Before monitoring an interface, determine its SNMP `ifIndex`.

Example:

```bash
snmpwalk -v2c -c public 172.26.127.143 \
1.3.6.1.2.1.31.1.1.1.1
```

Example output:

```text
IF-MIB::ifName.1 = STRING: 1/1/1
IF-MIB::ifName.2 = STRING: 1/1/2
IF-MIB::ifName.3 = STRING: 1/1/3
```

In this case:

```text
Interface 1/1/3 = ifIndex 3
```

Always verify the ifIndex before creating interface services.

---

## Adding a New Interface

Copy an existing interface definition:

```bash
cp SWLOCAL01-port-1-1-3.cfg \
   SWLOCAL01-port-1-1-24.cfg
```

Update:

```text
Interface Name
ifIndex
PoE Index
```

No SNMP OIDs need to be modified.

---

## Configuration Validation

Verify Nagios configuration:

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
systemctl restart nagios
```

or

```bash
systemctl reload nagios
```

---

## Contributing

Pull requests are welcome.

If you would like to improve support for Aruba CX platforms, additional sensors, or new monitoring modes, feel free to submit a contribution.

---

## License

MIT License.
